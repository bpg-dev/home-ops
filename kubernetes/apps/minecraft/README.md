# Minecraft on Kubernetes (Talos + Flux + Cilium + Envoy Gateway)

This repo runs multiple Minecraft servers in the `minecraft` namespace using GitOps (Flux) and Cilium L2 LoadBalancers.

## High-level architecture

- **Game traffic (TCP 25565)**: handled by **`minecraft-router`** (`ghcr.io/itzg/mc-router`)
  - Exposed as a **Cilium `LoadBalancer`** on a fixed LAN IP
  - Routes players to backend servers based on the requested hostname (SRV / SNI-style routing)
- **Minecraft servers**:
  - **`survival`**: Paper, itzg Minecraft chart (`itzg/minecraft-server-charts`). Online-mode, no whitelist. **LAN / WireGuard only.**
  - **`modded`**: Fabric + Modrinth mods, `bjw-s/app-template` chart running `ghcr.io/itzg/minecraft-server`. Offline-mode, whitelist enforced. **Reachable from the internet** as `modded.${SECRET_DOMAIN}`.
  - **`world`**: same stack, mods and whitelist as `modded`, with a separate world (survival game mode, normal difficulty). **Reachable from the internet** as `world.${SECRET_DOMAIN}`.
  - **`vanilla`**: plain Mojang Java server (`TYPE: VANILLA`, no mod loader, no mods), same chart, offline-mode and whitelist as `world`. **Reachable from the internet** as `vanilla.${SECRET_DOMAIN}`.
  - **`vanilla-br`**: plain **Bedrock** Dedicated Server (`ghcr.io/itzg/minecraft-bedrock-server`). Does not use mc-router; it has its own LoadBalancer IP. Xbox sign-in, no allowlist. **LAN / WireGuard only.**
- **Web UIs (BlueMap)**: exposed via **Gateway API `HTTPRoute`** through Envoy Gateway
  - Default in this repo: **internal-only** (uses `envoy-internal` in the `network` namespace)
- **Backups**: Volsync component is enabled for Minecraft apps (PVC + ReplicationSource/Destination pattern)
- **Secrets**: External Secrets Operator pulls from 1Password (no raw Secrets committed)

## Diagrams

### Game traffic (internet → LAN → mc-router → backends)

```mermaid
flowchart LR
  client[Internet Minecraft client] -->|"modded.domain / world.domain → CNAME apex.bpghome.net (ddclient DDNS)"| edge["OPNsense WAN (PPPoE)"]
  edge -->|"Destination NAT TCP 25565 → 192.168.1.40"| lb["Cilium LB IP - 192.168.1.40"]
  lanClient[LAN client] -->|"dnsmasq host override → 192.168.1.40"| lb
  lb --> routerSvc["minecraft-router Service (LoadBalancer)"]
  routerSvc --> routerPod[mc-router Pod]

  routerPod -->|"host = modded.domain"| modded[Service: modded]
  routerPod -->|"host = world.domain"| world[Service: world]
  routerPod -->|"host = vanilla.domain"| vanilla[Service: vanilla]
  routerPod -->|"host = mc.domain (LAN-only name)"| survival[Service: survival]
  routerPod -->|"bare IP / unknown host"| drop[connection closed]
```

Notes:

- The cluster provides the **LAN entrypoint** (`192.168.1.40:25565`). LAN clients resolve `mc.`, `modded.`, `world.` and `vanilla.` to that IP via dnsmasq host overrides on OPNsense. A new Java server needs its own override there; it is not in Git.
- **Public path (`modded` since 2026-09-10, `world` since 2026-09-27, `vanilla` since 2026-12-31)**:
  - `modded.${SECRET_DOMAIN}` is a **DNS-only** (not proxied) Cloudflare CNAME to `apex.bpghome.net`, created by external-dns from `modded/app/dnsendpoint.yaml`. `world.${SECRET_DOMAIN}` and `vanilla.${SECRET_DOMAIN}` are the same, from their own `app/dnsendpoint.yaml`.
  - `apex.bpghome.net` is kept current by the **os-ddclient** plugin on OPNsense (PPPoE address can change).
  - OPNsense **Firewall → NAT → Destination NAT** rule "Minecraft modded (mc-router)": WAN, TCP `25565` → `192.168.1.40:25565`, firewall rule = Pass. The one rule serves every published server. If the rule is saved but `pfctl -sn | grep 25565` shows nothing, run `configctl filter reload`.
  - mc-router routes on the hostname the client typed, so the CNAME chain is transparent.
- `mc.${SECRET_DOMAIN}` has **no public DNS record**; survival is only reachable from the LAN or WireGuard.
- **mc-router MUST NOT set `DEFAULT`.** With the port forwarded, a default backend would send every bare-IP / unknown-hostname connection (scanners, the ISP reverse-DNS name, status checkers) to that server. Survival was briefly exposed this way on 2026-09-10.
- Verify from outside without leaving the LAN: `curl -s https://api.mcstatus.io/v2/status/java/modded.<domain>` should be `online: true`; the same query for the bare WAN IP and for `mc.<domain>` must be `online: false`.
- The router API (8080) is **not required** for game traffic.

### Bedrock traffic (LAN → Cilium LB → vanilla-br)

Bedrock does not go through mc-router (it routes Java only) and is not published.

```mermaid
flowchart LR
  lanClient[LAN Bedrock client] -->|"TCP 19132 signaling, then UDP 19140-19155"| lb["Cilium LB IP - 192.168.1.41"]
  lb --> svc["vanilla-br Service (LoadBalancer)"]
  svc --> pod[Bedrock Dedicated Server pod]
```

Notes:

- Since Bedrock 1.26.50 the server uses the **NetherNet** transport: a TCP handshake on `19132`, then one UDP port per player from `SERVER_UDP_PORTS`. Nothing listens on UDP `19132` any more.
- During the handshake the server tells the client which IP and UDP port to use. `SERVER_PUBLIC_IP` in the HelmRelease must therefore equal the LoadBalancer IP, and the UDP range must match the Service ports (at least `MAX_PLAYERS` of them).
- LAN clients resolve `vanilla-br.${SECRET_DOMAIN}` through k8s-gateway, from the `external-dns.alpha.kubernetes.io/hostname` annotation on the Service. external-dns does not watch Services, so no public record is created.
- **LAN discovery**: clients broadcast a request on UDP `7551` and the server answers from its own address; the reply carries the server name and an ID but no IP or port, so the client uses the address the reply came from. A broadcast never reaches a pod IP or a LoadBalancer IP, so the pod runs with `hostNetwork: true` and `ENABLE_LAN_VISIBILITY: "true"`. It then shows up under "LAN Games" for devices on the node subnet (`192.168.1.0/24`), at the IP of whichever node runs the pod. Devices on other VLANs do not see it.
- Adding it by address still works: `vanilla-br.<domain>` or `192.168.1.41`, port `19132`.
- Host networking means the server process shares the node's network namespace (it still runs as non-root, read-only, with all capabilities dropped) and binds TCP `19132`, UDP `19140-19155` and UDP `7551` on that node.
- Publishing it would need OPNsense forwards for TCP `19132` and the whole UDP range, and `SERVER_PUBLIC_IP` set to the WAN address, which breaks LAN play unless NAT reflection is on. Not done.

### Web UIs (BlueMap) (LAN → Envoy Gateway → HTTPRoute → service)

```mermaid
flowchart LR
  lan[LAN client] -->|HTTPS 443| gw["Envoy Gateway - envoy-internal"]
  gw --> hr1["HTTPRoute mc.<domain>"]
  hr1 --> bm1["Service survival-minecraft-bluemap 8100"]

  gw --> hr2["HTTPRoute modded.<domain>"]
  hr2 --> bm2["Service modded 8100"]

  gw --> hr3["HTTPRoute world.<domain>"]
  hr3 --> bm3["Service world 8100"]
```

## Network / IPs

### Cilium LB IP pool

The cluster advertises `LoadBalancer` IPs on the LAN using Cilium L2:

- Cilium pool: `192.168.1.0/24` (see `kubernetes/apps/kube-system/cilium/app/networks.yaml`)

### Reserved IPs used by Minecraft

- **`minecraft-router`** (Java game entrypoint): `192.168.1.40`
- **`vanilla-br`** (Bedrock, TCP 19132 + UDP 19140-19155): `192.168.1.41`

Notes:

- These are allocated via Cilium LB IPAM annotations (`lbipam.cilium.io/ips`).
- “Free” in Kubernetes does not guarantee “free” on your LAN; keep these outside your router’s DHCP pool.

## DNS / hostnames

This repo avoids committing real domains. Hostnames use `${SECRET_DOMAIN}`, which is provided via Flux substitutions from `cluster-secrets`.

Examples:

- `minecraft-router` API: `minecraft-router.${SECRET_DOMAIN}` (internal HTTPRoute)
- `survival` game: `mc.${SECRET_DOMAIN}` (LAN host override only, no public record)
- `modded` game: `modded.${SECRET_DOMAIN}` (LAN host override + public DNS-only CNAME via `DNSEndpoint`)
- `world` game: `world.${SECRET_DOMAIN}` (LAN host override + public DNS-only CNAME via `DNSEndpoint`)
- `vanilla` game: `vanilla.${SECRET_DOMAIN}` (LAN host override + public DNS-only CNAME via `DNSEndpoint`)
- `vanilla-br` game: `vanilla-br.${SECRET_DOMAIN}` (LAN only, answered by k8s-gateway from the Service annotation)
- `survival` BlueMap: `bluemap-mc.${SECRET_DOMAIN}` (internal HTTPRoute)
- `modded` BlueMap: `bluemap-modded.${SECRET_DOMAIN}` (internal HTTPRoute)
- `world` BlueMap: `bluemap-world.${SECRET_DOMAIN}` (internal HTTPRoute)

external-dns runs with `--cloudflare-proxied` (everything proxied by default). A game hostname must opt out with
`providerSpecific: external-dns.alpha.kubernetes.io/cloudflare-proxied: "false"` — note the **`alpha`** prefix; external-dns v0.21
silently ignores the newer unprefixed key and the record comes up proxied, which breaks raw-TCP Minecraft.

## Components in this directory

### `router/` (mc-router)

- Provides a **single stable IP** for game clients on port `25565`.
- Backend servers set `mc-router.itzg.me/externalServerName` so mc-router can route correctly.
- The router also exposes an **HTTP API + Prometheus metrics** on port `8080` (kept **internal-only** in this repo).
- **No `DEFAULT` backend** (see the game-traffic notes above). Unknown hostnames are dropped, which is what keeps survival off the internet.
  - Upstream docs: [`itzg/mc-router`](https://github.com/itzg/mc-router)

### `survival/`

- Runs Paper (`TYPE: PAPER`) via the itzg chart. Online-mode, no whitelist.
- **Not published**: no public DNS record, and mc-router has no default route to it. LAN / WireGuard only.
- Exposes:
  - Game service (routed through `minecraft-router`)
  - BlueMap on port `8100` via an internal `HTTPRoute`
  - RCON in-cluster only (`ClusterIP`): `kubectl exec -n minecraft deploy/survival-minecraft -- rcon-cli <command>`

### `modded/`

- Runs Fabric (`TYPE: FABRIC`) with Modrinth-managed mods (`MODRINTH_PROJECTS`) using `bjw-s/app-template`.
- **Offline-mode** (`ONLINE_MODE: false`): players are identified by the offline UUID `md5("OfflinePlayer:<name>")`.
  Both `OPS` and `WHITELIST` in the HelmRelease are lists of these UUIDs (comment maps UUID → name). Compute one with:
  `python3 -c 'import hashlib,uuid,sys;print(uuid.UUID(bytes=hashlib.md5(("OfflinePlayer:"+sys.argv[1]).encode()).digest(),version=3))' <name>`
  Do **not** list bare usernames: itzg resolves them to online Mojang UUIDs, which never match here.
- **Whitelist enforced** (`EXISTING_WHITELIST_FILE: SYNCHRONIZE`, `ENFORCE_WHITELIST: true`): `whitelist.json` is rewritten from Git on every start, so removing a UUID revokes access.
- **Published to the internet** as `modded.${SECRET_DOMAIN}` (see game-traffic notes). Adding a player = add their offline UUID to `WHITELIST`, commit, Flux restarts the pod.
- Mod downloads happen at **every startup** from `api.modrinth.com` / `cdn.modrinth.com`. Zenarmor on OPNsense has false-positived `modrinth.com` twice (DNS rewrite 2026-07, TLS reset 2026-09); the whitelist entry lives in Zenarmor's `global_sites` and is **wiped by an OPNsense reinstall**. Symptom: pod CrashLoopBackOff in the `modrinth` init step with `Connection closed while SSL/TLS handshake was in progress`.
- Exposes:
  - Game service (routed through `minecraft-router`)
  - BlueMap on port `8100` via an internal route (as configured in the Helm values)

### `world/`

- Clone of `modded/`: same image, Fabric version, `MODRINTH_PROJECTS` list, offline-mode and whitelist handling. Everything in the `modded/` section applies, including the Modrinth/Zenarmor startup dependency.
- Differences from `modded`:
  - `MODE: survival`, `DIFFICULTY: normal` (modded is `easy`)
  - `OPS` lists both MrPurgen and alix_kb (modded ops alix_kb only)
  - `MAX_MEMORY` / memory request `8G` (modded is `12G`)
- **Keep the mod list in sync by hand**: adding a mod to one server does not add it to the other.
- **Published to the internet** as `world.${SECRET_DOMAIN}`.
- Exposes:
  - Game service (routed through `minecraft-router`)
  - BlueMap on port `8100` via an internal route at `bluemap-world.${SECRET_DOMAIN}`

### `vanilla/`

- Plain Mojang Java server: `TYPE: VANILLA`, no mod loader, no mods, no plugins, so no BlueMap and no web route.
- Same image, chart (`bjw-s/app-template`), **offline-mode** and **whitelist** handling as `modded` and `world`; `OPS` and `WHITELIST` hold the same two offline UUIDs.
- `MODE: survival`, `DIFFICULTY: easy`, `MAX_MEMORY: 3G`.
- **Published to the internet** as `vanilla.${SECRET_DOMAIN}`.
- No Modrinth downloads at startup, so the Zenarmor dependency described under `modded/` does not apply; the server jar still comes from Mojang on first start and on a `VERSION` bump.
- RCON in-cluster only: `kubectl exec -n minecraft deploy/vanilla -- rcon-cli <command>`

### `vanilla-br/`

- Plain Bedrock Dedicated Server via `bjw-s/app-template` running `ghcr.io/itzg/minecraft-bedrock-server`. No packs or add-ons.
- `ONLINE_MODE: true` (Xbox/Microsoft sign-in required), `ALLOW_LIST: false`: anyone on the LAN with an account can join. No ops are set; add `OPS` (gamertags or XUIDs) to the HelmRelease when needed.
- **`VERSION: LATEST`**: the server binary is not in the image, it is downloaded from Mojang at every pod start, so a restart can upgrade the game. Bedrock clients update themselves and refuse an older server, which is why the version is not pinned. If players report "outdated server", restart the pod.
- Own LoadBalancer on `192.168.1.41`, **LAN / WireGuard only**, and `hostNetwork: true` for LAN discovery (see the Bedrock traffic notes above).
- Console commands: `kubectl exec -n minecraft deploy/vanilla-br -- send-command <command>`; the output goes to the pod log.
- Not in `minecraft-status-exporter`: `mc-monitor status-bedrock` speaks the old RakNet ping and returns nothing useful for a NetherNet server.

## Adding a new Minecraft server (extensibility)

There are a few good options depending on how “opinionated” you want the deployment to be.

### Creating a new server folder from Jinja templates

This repo uses `makejinja` to render templates from `templates/config/` into `kubernetes/` (see `makejinja.toml` and `task configure`).

To scaffold a new Paper server using the itzg chart:

- **Option 1 (recommended): render first, then copy plain YAML**
  - Run `task configure` (renders all templates), or `makejinja`
  - Copy the rendered scaffold:
    - From: `kubernetes/apps/minecraft/_templates/server-paper-itzg/`
    - To: `kubernetes/apps/minecraft/<server>/`
- **Option 2: copy directly from templates**
  - Copy:
    - From: `templates/config/kubernetes/apps/minecraft/_templates/server-paper-itzg/`
    - To: `kubernetes/apps/minecraft/<server>/`
  - Then remove the `.j2` suffix from the copied files (they’re plain YAML with placeholders):
    - Example: `ks.yaml.j2` → `ks.yaml`
    - Example: `app/helmrelease.yaml.j2` → `app/helmrelease.yaml`
- **Replace placeholders** in the copied files:
  - `REPLACE_ME_SERVER` → your server name (e.g. `creative`)
  - `REPLACE_ME_OPS` → comma-separated ops list/usernames
  - Update hostnames (e.g. `creative.${SECRET_DOMAIN}`) and any resources you want (memory, plugins, etc.)
- **Register the new server**:
  - Add `./<server>/ks.yaml` to `kubernetes/apps/minecraft/kustomization.yaml` (resources list, alphabetically)
- **If you want status metrics** (`minecraft_status_*`):
  - Add the new server endpoint to `kubernetes/apps/minecraft/status-exporter/app/helmrelease.yaml` targets
- **Quick local sanity check**:
  - `kubectl kustomize kubernetes/apps/minecraft/<server>/app`

Templates included:

- Server scaffold: `templates/config/kubernetes/apps/minecraft/_templates/server-paper-itzg/`
- World import helpers (Garage): `templates/config/kubernetes/apps/minecraft/_templates/world-import/`

### Option A (recommended for most): itzg chart (`itzg/minecraft-server-charts`)

Use this when you want a standard, batteries-included Minecraft server setup with minimal YAML.

- **Pros**: purpose-built chart, clean values, easiest path for additional servers
- **Cons**: you need to follow the chart’s value schema (e.g., `extraVolumes` entries must include both `volumes` + `volumeMounts`)

### Option B: `bjw-s/app-template` + `ghcr.io/itzg/minecraft-server`

Use this when you want maximum flexibility (multiple containers, sidecars, custom init logic) at the cost of more YAML.

- **Pros**: extremely flexible; fits “non-standard” needs (custom init flows, extra containers, etc.)
- **Cons**: more to maintain per-server

### What you need to wire for any new server

- **Directory structure**:
  - `kubernetes/apps/minecraft/<new-server>/ks.yaml`
  - `kubernetes/apps/minecraft/<new-server>/app/*`
- **mc-router routing**:
  - Pick a hostname: `<new-server>.${SECRET_DOMAIN}`
  - Ensure the backend server announces the hostname to mc-router (e.g., set `mc-router.itzg.me/externalServerName: <new-server>.${SECRET_DOMAIN}` on the Service/Pod per the chart/docs pattern)
  - Do **not** add a `minecraft-router` `DEFAULT` for "connect by IP": port 25565 is forwarded from the internet, so a default backend is exposed to every scanner. Hostname routing only.
- **Publishing to the internet (optional)**:
  - Add a `DNSEndpoint` (copy `modded/app/dnsendpoint.yaml`): CNAME `<new-server>.${SECRET_DOMAIN}` → `apex.bpghome.net`, with the `alpha`-prefixed `cloudflare-proxied: "false"` property
  - No new NAT rule is needed; the existing 25565 forward reaches mc-router, which routes on hostname
  - Only publish servers that are offline-mode **with a whitelist**, or online-mode with a whitelist
- **BlueMap (optional)**:
  - Expose via `HTTPRoute` through `envoy-internal` (internal-only) or `envoy-external` (public) in the `network` namespace
  - Use `${SECRET_DOMAIN}` placeholders (no hardcoded domains in Git)
- **Metrics (recommended)**:
  - Paper performance via `PrometheusExporter` (`mc_*`)
  - Status via `minecraft-status-exporter` (`minecraft_status_*`) — add the new server to the exporter’s target list
  - Router metrics already cover frontend/backend traffic (`mc_router_*`)

## Backups (Volsync)

Minecraft apps enable the shared Volsync component at the Flux `Kustomization` level.

At a high level:

- A PVC named `${APP}` is created with a `dataSourceRef` to a `ReplicationDestination`
- Volsync schedules and stores snapshots using Kopia (configured under `volsync-system/`)

Restore notes:

- Follow the repo restore scripts/runbooks (see `scripts/restore-volsync-populator.sh` and `docs/VOLSYNC_POPULATOR_RESTORE.md`).

## Importing an existing world (ZIP) as a new server

GitOps-friendly options (pick one):

### Option 1 (best if you already use Volsync): restore from backups

If the world exists as a PVC backup already, prefer Volsync restore/populator flows (fast, repeatable, and doesn’t require bundling large ZIPs).

### Option 2: one-shot Kubernetes Job that unzips into the new server’s PVC (recommended for ZIPs)

Avoid committing large ZIP files into Git. Instead:

- Put the ZIP somewhere fetchable from the cluster (**S3 is ideal**).
- Prefer a **pre-signed HTTPS URL** (no long-lived S3 credentials in-cluster), otherwise store S3 credentials in an `ExternalSecret`.
- Create a **temporary Job manifest** in the new server’s `app/` directory that:
  - mounts the new server PVC
  - downloads the ZIP from S3/HTTPS
  - unzips into the correct directory
  - is idempotent (won’t clobber an existing world)
- Commit/push, let Flux run it, then remove the Job manifest after it completes.

Minimal example (pre-signed URL; adapt volume/secret names and unzip paths to your world ZIP layout):

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: import-world
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: import
          image: ghcr.io/onedr0p/alpine:3.20.3
          command: ["sh", "-lc"]
          args:
            - |
              set -eu
              apk add --no-cache curl unzip
              # Idempotent: only import if the main world directory doesn't exist yet
              if [ -d /data/world/region ]; then
                echo "World already present; skipping"
                exit 0
              fi
              curl -fsSL "$WORLD_ZIP_URL" -o /tmp/world.zip
              rm -rf /tmp/unzip
              mkdir -p /tmp/unzip /data/world
              unzip -q /tmp/world.zip -d /tmp/unzip

              # Normalize ZIP layout:
              # - If ZIP contains a top-level "world/" directory, move its content into /data/world
              # - Otherwise treat ZIP as "flat" and move everything into /data/world
              if [ -d /tmp/unzip/world ]; then
                cp -a /tmp/unzip/world/. /data/world/
              else
                cp -a /tmp/unzip/. /data/world/
              fi
          env:
            - name: WORLD_ZIP_URL
              valueFrom:
                secretKeyRef:
                  name: import-world
                  key: world-zip-url
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: <new-server-pvc-name>

```

Notes:

- Minecraft typically expects the primary world directory to be `/data/world` (plus `world_nether` / `world_the_end`), unless you set `level-name` (or `LEVEL_NAME`) to something else.
- Ensure the ZIP extracts to the expected directory structure (some ZIPs have a top-level `world/` folder; others are “flat”).

Alternative (S3 credentials instead of pre-signed URL):

- Use an `ExternalSecret` to create `Secret/import-world` with keys like:
  - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
  - `AWS_REGION` (or `AWS_DEFAULT_REGION`; many tools accept either — `us-east-1` is usually fine for S3-compatible)
  - `S3_BUCKET`, `S3_KEY`
  - **For Garage (S3-compatible)**: `AWS_ENDPOINT_URL` (e.g. `https://garage.<domain>` or your internal service URL)
- Use a small S3 copy tool image (e.g. `ghcr.io/peak/s5cmd`) to fetch `s3://$S3_BUCKET/$S3_KEY` to `/tmp/world.zip`.
- Unzip into a staging dir and then normalize to the expected layout so both ZIP shapes work:
  - ZIP contains `world/` at the top → move that into `/data/world`
  - ZIP is “flat” (has `region/` etc. at the top) → move contents into `/data/world`

Tip: make the import idempotent by skipping when `/data/world/region` already exists.

## Metrics & Grafana dashboards

This repo exposes **three** categories of Minecraft-related metrics and provisions Grafana dashboards for each.

### Metrics

- **mc-router metrics** (`mc_router_*`)
  - Source: `minecraft-router` (mc-router HTTP API / metrics on `:8080`)
  - Scrape: `ServiceMonitor/minecraft-router` in `minecraft`
- **Server status metrics** (`minecraft_status_*`)
  - Source: `minecraft-status-exporter` (`mc-monitor export-for-prometheus`)
  - Scrape: `ServiceMonitor/minecraft-status-exporter` in `minecraft`
- **Paper server performance metrics** (`mc_*`)
  - Source: Paper plugin `PrometheusExporter` inside `survival` and `modded` (default port `9940`)
  - Scrape:
    - `ServiceMonitor/modded` in `minecraft`
    - `ServiceMonitor/survival-minecraft-metrics` in `minecraft`

### Grafana dashboards

Dashboards are managed via Grafana Operator `GrafanaDashboard` CRs, backed by JSON stored in ConfigMaps:

- **Router**: `kubernetes/apps/observability/grafana/app/dashboards/minecraft-router.json`
- **Status**: `kubernetes/apps/observability/grafana/app/dashboards/minecraft-status.json`
- **Performance**: `kubernetes/apps/observability/grafana/app/dashboards/minecraft-performance.json`

### Finding the dashboards in Grafana

- The dashboards are provisioned into the Grafana instance selected by `grafana.internal/instance=grafana` (Grafana Operator).
- No explicit folder is set, so they show up in Grafana’s **default folder**. Use the dashboard search with these titles:
  - **Minecraft Router (mc-router)**
  - **Minecraft Status (mc-monitor)**
  - **Minecraft Performance (PrometheusExporter)**

### Gotchas (things we already hit once)

- **itzg chart volume injection**: `minecraft` chart `v5.x` expects `extraVolumes` entries to include both `volumes` and `volumeMounts` (there is **no** `extraVolumeMounts` key). If mounts don’t render, plugin configs silently won’t apply.
- **Flux `commonMetadata.labels` impacts selectors**: `survival/ks.yaml` applies `app.kubernetes.io/name: survival`, so Service/ServiceMonitor label selectors must match the *post-kustomize* labels.
- **Exporter bind address**: if `PrometheusExporter` is configured with `host: localhost`, Prometheus scrapes will fail with `connection refused`. Bind to `0.0.0.0` in `plugins/PrometheusExporter/config.yml`.

## Secrets (External Secrets Operator / 1Password)

Minecraft secrets are sourced from 1Password via External Secrets Operator (ESO).

### `survival` RCON secret

The `survival` server expects a Kubernetes Secret named `survival` containing:

- **`rcon-password`**: the RCON password used by the chart (`minecraftServer.rcon.existingSecret: survival`)

This Secret is created by `ExternalSecret/minecraft/survival` by reading the 1Password field:

- **`minecraft/RCON_PASSWORD`** (item/field path; adjust to your vault conventions)

If the 1Password key/field does not exist, ESO will not create `Secret/survival`, and the pod will fail with:

- **`CreateContainerConfigError`** / **`secret "survival" not found`**

## Operations

### Check status (cluster)

```bash
kubectl get pods -n minecraft
kubectl get svc -n minecraft
kubectl get httproute -n minecraft
```

### Flux reconcile (GitOps)

```bash
flux reconcile ks survival -n minecraft --with-source
flux reconcile ks modded -n minecraft --with-source
flux reconcile ks world -n minecraft --with-source
flux reconcile ks vanilla -n minecraft --with-source
flux reconcile ks vanilla-br -n minecraft --with-source
flux reconcile ks minecraft-router -n minecraft --with-source
```

### Troubleshooting tips

- If game traffic isn’t reaching a server:
  - Verify `minecraft-router` Service has the expected LB IP (`192.168.1.40`)
  - Verify each server sets `mc-router.itzg.me/externalServerName` to the expected hostname
  - `kubectl -n minecraft logs deploy/minecraft-router` shows `Connecting to backend ... server=<host>` per connection, or `Unable to find registered backend` for unknown hosts
- If `modded` isn’t reachable from the internet (but works on the LAN):
  - `dig @1.1.1.1 modded.<domain>` must return the CNAME to `apex.bpghome.net` and then the current WAN IP (not a `172.64.x.x` / `104.x` Cloudflare edge IP — that means the record is proxied)
  - `dig @1.1.1.1 apex.bpghome.net` must equal the OPNsense WAN address; if not, check the os-ddclient plugin on OPNsense
  - `ssh root@opnsense 'pfctl -sn | grep 25565'` must show the `rdr pass` rule; if the rule exists in the UI but not here, `configctl filter reload`
  - `curl -s https://api.mcstatus.io/v2/status/java/modded.<domain>` gives an outside-in answer (cached ~1 min)
- If `modded` crashloops right after a restart, check for the Modrinth/Zenarmor TLS block described under `modded/` above before touching the HelmRelease
- If a whitelisted player is refused on `modded`, recompute their offline UUID from the exact username (case-sensitive) and compare with `/data/whitelist.json` in the pod
- If BlueMap isn’t reachable:
  - Confirm the `HTTPRoute` parentRef uses `envoy-internal` and `namespace: network`
  - Check Envoy Gateway is healthy in the `network` namespace
