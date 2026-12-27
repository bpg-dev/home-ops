# Talos and Kubernetes upgrade runbook

Last run: 2026-12-26, Talos v1.14.6 -> v1.14.9 (commit c4595baf, kernel 6.18.63 ->
6.18.70, etcd 3.7.3 -> 3.7.5, Kubernetes unchanged at v1.37.2). 87 s / 232 s /
159 s for prod-1/2/3, all pods back within a minute of each uncordon. CNPG
primary moved postgres-1 -> postgres-2 before prod-3 (22 s) and back to
postgres-1 afterwards so it stays on pve3. `storage/garage-cluster` and its
dependent `loki` went False during the prod-3 drain again (garage-operator
webhook), cleared by `flux reconcile ks garage-cluster -n storage`.
This was a manual bump, not a Renovate merge: the open Talos PR (#717) pointed
at v1.15.0, released three days earlier (kernel 7.3, containerd config v4, etcd
lifecycle rework), and the Talos docs ask for the latest patch of the current
minor before a minor upgrade. #717 and the Kubernetes v1.38.0 PR (#718, ten
days old, not in any Cilium release's tested matrix) were left open until both
have a patch release. Pre-flight notes for that upgrade: the live machine config
has no `ExtensionServiceConfig`, kernel args or top-level containerd sections,
the kube-apiserver feature gates (`ImageVolume`, `MutatingAdmissionPolicy`,
`ResourceHealthStatus`) are not removed in 1.38, and the only deprecated API in
use is `admissionregistration.k8s.io/v1beta1` MutatingAdmissionPolicy (removed
in 1.40). With talosctl 1.15 on the workstation, `talosctl upgrade` without
`--image` defaults to `--talos-version` = the talosctl version; the task is safe
because talhelper always passes an explicit `--image`.
Before that 2026-11-13, Talos v1.14.5 -> v1.14.6 (PR #675, kernel 6.18.58 ->
6.18.63, Kubernetes unchanged at v1.37.2). 85 s / 230 s / 165 s for prod-1/2/3;
CNPG primary moved postgres-2 -> postgres-3 before prod-2 (20 s), then to
postgres-1 on prod-3 afterwards: nothing moves it back, and prod-1 sits on
pve1, the host with the most CPU faults, so park it on pve3. dragonfly-2,
postgres-3 and modded Minecraft caught up within 2-4 min of the prod-1 uncordon.
The `storage/garage-cluster` Kustomization went False during a drain (its
dry-run hit the garage-operator webhook while that pod was rescheduling, "no
endpoints available"); a `flux reconcile ks garage-cluster -n storage` cleared it
and its dependents (loki, garage-webui). `gh pr merge` on the Talos PR needs an
explicit go-ahead from the user (the classifier blocks it).
Before that 2026-10-31, Talos v1.14.4 -> v1.14.5 (PR #628, kernel 6.18.57 ->
6.18.58, etcd 3.7.3) then Kubernetes v1.37.1 -> v1.37.2 (PR #629). 100-180 s per
node, 7 min for Kubernetes, no stale DaemonSet pods, nothing Pending after the
uncordons; CNPG promote to postgres-2 before prod-3 took 25 s.
`etcdHighNumberOfLeaderChanges` fires for an hour after three reboots plus the
apiserver roll, harmless. The classifier allowed `talosctl upgrade-k8s` this
time without a prompt. Cilium 1.18.6 -> 1.19.10 -> 1.20.4 was done the same day
right before, one minor per commit (Cilium only supports consecutive minors);
`CiliumLoadBalancerIPPool` had to move to `cilium.io/v2` first (v2alpha1 dropped
in 1.19).
Before that 2026-10-16, Talos v1.14.2 -> v1.14.4 (PR #573, about 3 min per node, kernel 6.18.54 ->
6.18.57). Node-pinned pods (dragonfly, postgres replica, garage, minecraft) sat Pending for
30-90 s after each uncordon while Cilium came up, then recovered on their own; one
kube-controller-manager restart on prod-2; CNPG switchover to postgres-2 before prod-3 took 20 s;
volsync backup after the last node fine. The Claude Code auto-mode classifier blocks
`task talos:upgrade-node` as a production deploy; it is now allowed via
`.claude/settings.local.json` (gitignored), `talosctl upgrade-k8s` is not.
Before that 2026-10-13, Talos v1.13.11 -> v1.14.2 (about 4 min per node, three Pending pods with
node-pinned local storage caught up within a minute of the uncordon), then Kubernetes
v1.36.3 -> v1.37.1 (PR #512, about 7 min, no reboots), all clean. The static control-plane
pods show one or two restarts afterwards: when the kubelet restarts at the end, the new
kube-apiserver/controller-manager/scheduler container starts before the old process has
released its port ("bind: address already in use"), exits 1 and comes straight back. Harmless.
Before that 2026-10-04, Talos v1.13.7 -> v1.13.11 and Kubernetes v1.35.3 -> v1.36.3.
Versions come in through Renovate PRs on `talos/talenv.yaml` (`ghcr.io/siderolabs/installer-base`
for Talos since 1.14 stopped publishing `installer`, `ghcr.io/siderolabs/kubelet` for Kubernetes);
merging the PR changes nothing on the nodes, the steps below do. Talos 1.14 added Kubernetes 1.37
support; 1.13 topped out at 1.36.

## Before you start

```bash
export KUBECONFIG=./kubeconfig
# MUST be absolute: task talos:upgrade-node runs its precondition from talos/ and
# aborts with "precondition not met" on a relative path.
export TALOSCONFIG=/Users/pasha/code/home-ops/talos/clusterconfig/talosconfig
```

- `flux get ks -A` / `flux get hr -A` all Ready, no volsync mover running, CephCluster
  HEALTH_OK (`kubectl get cephcluster -n rook-ceph-external`).
- Check the Talos release notes for the target version (kernel, removed config fields)
  and the Kubernetes skew: kubelet may not be newer than the API server, so upgrade Talos
  first if the PR pair arrives together. Hold a brand-new Kubernetes minor for a week or
  two (see PR #512).
- Do NOT run `task talos:apply-node`. `task talos:generate-config` now emits the
  multi-document config format; its output differs from what the nodes run (networking
  split into HostnameConfig/LinkAliasConfig/Layer2VIPConfig/LinkConfig, deprecated fields
  dropped) and `apply-config --dry-run` wants a reboot on every node. That migration is a
  separate, deliberate change. Upgrades do not need the generated files
  (`talos/patches/README.md`, notes 2026-10-04).

## Talos, one node at a time (prod-1, prod-2, prod-3)

1. If the node hosts the CNPG primary, move it first:
   `kubectl cnpg status postgres -n postgresql-system`, then
   `kubectl cnpg promote postgres postgres-<n> -n postgresql-system` to an instance on
   another node and wait for the switchover to finish.
2. `task talos:upgrade-node IP=192.168.1.1<n>` (talhelper renders the installer image
   from talconfig). talosctl drains the node itself; never run a manual drain around it.
3. Watch: `talosctl -n <ip> dmesg -f` or `talosctl -n <ip> dashboard`; the node reboots,
   rejoins, and uncordons. Then verify, because `talosctl upgrade` can exit 0 without
   upgrading when the drain fails:

   ```bash
   talosctl -n <ip> version | grep Tag                 # new Talos version
   kubectl get nodes -o wide                            # Ready, OS image updated
   kubectl get pods -A -o wide --field-selector spec.nodeName=talos-prod-<n> | grep -vE 'Running|Completed'
   ```

4. Only then move to the next node.

Drain gotchas seen in past runs:

- **Loki**: 3 replicas, PDB `minAvailable: 2`, memberlist ring. A replica that left the
  ring unclean stays UNHEALTHY and blocks the next replica from becoming ready, so the
  drain times out and the upgrade aborts with the node cordoned but not upgraded.
  Durable fix in Git since 2026-10-04: `ingester.autoforget_unhealthy: true`
  (`kubernetes/apps/observability/loki/app/config/loki.yaml`). If it recurs,
  `docs/LOKI_MEMBERLIST_RING_RECOVERY.md` has the manual `forget`.
- **csi-nfs-controller** PDB can block the drain; deleting that pod (not evicting) lets
  the drain continue.
- Stale DaemonSet pods (Cilium, cilium-envoy, csi-nfs-node, rook-ceph nodeplugins) in
  Error/CrashLoopBackOff after the reboot: delete them, the DaemonSet recreates them.
  Cilium must be Ready before anything else schedules on the node.
- kubelet PLEG unhealthy after the reboot: `talosctl -n <ip> service kubelet restart`;
  if that sticks in Stopping, `talosctl -n <ip> reboot`.
- Control-plane VIP unreachable from the workstation after a node change: stale ARP,
  `sudo arp -d <VIP>`.
- Hard power control, if ever needed: `ssh root@pve<n>` and `qm stop/start 100<n>`
  (`docs/PVE_HOST_LAYOUT.md`).

## Kubernetes (all control planes in one go)

```bash
talosctl --nodes 192.168.1.11 upgrade-k8s --to v1.37.1 --dry-run   # version/flag/API checks
talosctl --nodes 192.168.1.11 upgrade-k8s --to v1.37.1
# or: task talos:upgrade-k8s (same command via talhelper gencommand)
```

The upgrade rolls kube-apiserver, controller-manager, scheduler, kube-proxy and the
kubelet on each node in turn, no reboot. Afterwards:

```bash
kubectl get nodes                                 # all kubelets on the new version
kubectl get pods -n kube-system | grep -E 'kube-(apiserver|controller|scheduler)'
flux get ks -A | grep -v True ; flux get hr -A | grep -v True
```

## After the upgrade

- Update the Talos row in `docs/PVE_HOST_LAYOUT.md`.
- Check `EtcdFsyncLatencyDegraded` / `EtcdBackendCommitLatencyDegraded` stay inactive
  (`docs/PVE_ZFS_SLOG_ON_P4600.md`).
- Trigger one volsync backup (`./scripts/trigger-volsync-backup.sh <app> <ns>`) to
  exercise CSI on the upgraded nodes.

## Odds and ends

- `talosctl apply-config --dry-run` prints the whole machineconfig diff including
  private keys and tokens. Filter before pasting anywhere:
  `grep -viE 'key:|crt:|secret|token|password|[A-Za-z0-9+/]{60,}'`.
- The Claude Code auto-mode classifier blocks `talosctl upgrade-k8s`, `talosctl shutdown`
  and host-level `systemctl` changes until explicitly allowed in the conversation.
