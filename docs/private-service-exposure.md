# Private Service Exposure — Design

Status: **repo side implemented** (charts + ArgoCD apps committed); cluster rollout pending the user-side NetBird/UDM/MikroTik steps below. External facts verified against upstream sources (links inline); repo facts reference files in this repository.

Runbook for adding a service to the private plane: `docs/exposing-private-services.md`.

## 0. Topology (corrected)

Two separate routed networks, joined by one interconnect link:

- **Home network** — UniFi Dream Machine Pro is the router/firewall/DHCP/DNS for every home device (Fire TV sticks, laptops, TVs, phones; VLANs as configured). Devices keep using UDM-provided DNS; **no VPN client is installed on any of them**.
- **Cluster network** — MikroTik is the cluster's router/firewall: MetalLB BGP peer, public NAT for 80/443 → `192.168.254.2`, WireGuard control VPN for remote admin. It is *not* part of the home LAN and serves it no DHCP; its only DNS role is answering `internal.ldtteam.com` queries the UDM forwards to it (§4.7).
- **Interconnect** — an L3 link between UDM Pro and MikroTik (existing, or created per §4.8). Everything below hangs off this link; nothing else about either network changes.

Client planes that must reach private services:

| Plane | Path | Name resolution |
|---|---|---|
| Home LAN/VLAN clients | UDM Pro → interconnect → MikroTik → MetalLB VIP `.253.2` | UDM domain-forward rule → MikroTik static DNS entry |
| Remote NetBird peers | NetBird WireGuard via routing peer → `.253.2` | NetBird DNS nameserver `internal.ldtteam.com` → `10.1.0.1` (via `/32` resource) |
| Public internet | unchanged: WAN NAT → `.254.2` | public zone (Hetzner), untouched |

## 1. Current state (repo)

- Traefik chart `v40.2.0`, 3 replicas on nodes labeled `ldtteam.com/ingress: "true"`, Gateway API + experimental channel enabled, legacy CRDs kept (`core-service/templates/traefik.yaml`).
- Public path: MetalLB BGP pool `192.168.254.0/24` (my ASN 64513, peers 10.x.0.1 / ASN 64512), traefik public LB at `192.168.254.2`, MikroTik NATs WAN 80/443 → that IP. nginx→Traefik migration in progress (`ingressroute-tls-passthrough.yaml` catch-all).
- Certificates: cert-manager with `letsencrypt-dns` ClusterIssuer (Hetzner DNS-01 webhook), already used by ldtteam services; Cloudflare issuer for parchmentmc.
- Secrets: sealed-secrets; helper script `utils/create-secret-template.sh`.
- Node labels: `ldtteam.com/ingress-host: <router-ip>` pins MetalLB BGP speakers per segment (`core-charts/metallb-extras/templates/bgppeer.yaml`).

## 2. Goals → design mapping

| Goal | Mechanism |
|---|---|
| 1. Private reachability from every home device, never public | Second MetalLB pool + second Traefik entrypoint/Service; UDM static route + firewall allows toward the pool; MikroTik drop rule for WAN→pool; no public DNS record exists anywhere |
| 2. Remote access for laptops/phones, controlled & easy | NetBird routing-peer DaemonSet advertising **only** the private pool as a Network resource; policies gate who may use it; install app → done |
| 3. Generic HTTPS for exposed traffic | Per-service `Certificate` (DNS-01 via existing `letsencrypt-dns`) + `IngressRoute` bound to the internal entrypoint; one repeatable two-object pattern per service |

## 3. Architecture

```mermaid
flowchart LR
    subgraph home["Home network — UDM Pro router/firewall/DNS"]
        cli["Fire TV, laptop, TV…<br/>(DHCP DNS = UDM, no VPN client)"]
        udm["UDM Pro<br/>static route 192.168.253.0/24 → MikroTik<br/>domain forward:<br/>internal.ldtteam.com → MikroTik :53"]
    end

    subgraph remote["Remote devices"]
        dev["Laptop / Phone<br/>NetBird app"]
    end

    subgraph cluster["Cluster network — MikroTik edge + Andromeda k8s (MetalLB BGP)"]
        mt["MikroTik<br/>FW: drop WAN → 192.168.253.0/24<br/>routes home subnets via interconnect"]
        tint["traefik-internal LB .253.2:443<br/>entrypoint internal :8445"]
        routes["per-service IngressRoute + Certificate<br/>(ldtteam, parchmentmc, … namespaces)"]
        pub["public traefik LB 192.168.254.2<br/>(WAN NAT 80/443 — unchanged)"]
    end

    cli --> udm
    udm -->|"https://grafana.internal.ldtteam.com"| mt
    mt --- tint
    udm -.->|"DNS domain forward :53"| mt
    dev -->|"overlay WireGuard via routing peer advertising 192.168.253.0/24"| tint
    dev -.->|"NetBird DNS: internal.ldtteam.com → MikroTik"| mt
    tint --- routes
```

Principles:

- **One Traefik instance**, two exposure planes. The public plane (chart-managed `Service`, Gateway listeners, WAN NAT) is untouched; the private plane is a separate entrypoint + Service on its own IP. No second controller to operate.
- **One DNS authority for internal names**: MikroTik answers every `internal.ldtteam.com` name from a single static entry (§4.7). Home clients reach it through one UDM domain-forward rule (to the tunnel IP `10.254.253.1`); remote peers through a NetBird-pushed DNS nameserver (`10.1.0.1`, reachable over the overlay via a `/32` Network resource). Adding a service never touches UDM or NetBird config — and not even the RouterOS entry: `match-subdomain` covers new names automatically.
- **Least privilege for remote access**: the routing peer advertises only `192.168.253.0/24` as a Network resource. A compromised NetBird client reaches private services and nothing else (no LAN pivot into the home network, no exit node).
- **No new certificate infrastructure**: reuse `letsencrypt-dns` (DNS-01 needs no inbound reachability, which is exactly why it works for private names).

## 4. Components

### 4.1 Private IP space — second MetalLB pool

New pool `192.168.253.0/24`, advertised to the same BGP peers over the existing sessions; MikroTik learns it automatically (verify import policy accepts it). A separate /24 keeps the firewall boundary clean: "private = 192.168.253.0/24" is one rule, and no NAT ambiguity can arise inside the public pool.

`core-charts/metallb-extras/values.yaml` — add alongside `ipPool`:

```yaml
internalIpPool:
  name: internal
  ranges:
    - 192.168.253.0/24
```

One new template in `core-charts/metallb-extras/templates/`:

- `ippool-internal.yaml`: `IPAddressPool` named `internal`, `addresses: 192.168.253.0/24`, `autoAssign: true`.

No separate BGP advertisement is needed: the existing `bgpadvertisement.yaml` carries no selector, so it already advertises every LoadBalancer service IP in the cluster — internal-pool VIPs are announced automatically once allocated (a second advertisement would be redundant).

Verification after sync: `/routing bgp route print where dst-address~"192.168.253"` on MikroTik shows a `/32` per service IP from ASN 64513 — MetalLB advertises one /32 per allocated service address, not the whole pool prefix.

### 4.2 Traefik internal listener + Service

Chart fact (verified in `traefik-helm-chart v40.2.0`, `templates/_podtemplate.tpl`): **every** key under `ports:` becomes an entrypoint (`--entrypoints.<name>.address=…`); `expose` only controls inclusion in the chart-managed Service. Helm deep-merges, so adding one key keeps the chart defaults intact.

In `core-service/templates/traefik.yaml` valuesObject:

```yaml
ports:
  internal:
    port: 8445        # HTTPS-only private listener; not in any public NAT rule
    expose: false     # stays out of the chart-managed (public) Service
```

New `core-charts/traefik-extras/templates/service-internal.yaml`:

```yaml
# Private exposure plane. Reachable from home LAN/VLANs via the UDM static
# route and from remote devices via NetBird routing peers; never NATed on
# MikroTik, no public DNS record exists for it.
apiVersion: v1
kind: Service
metadata:
  name: traefik-internal
  namespace: traefik
  annotations:
    metallb.io/loadBalancerIPs: 192.168.253.2
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: traefik   # confirm with: kubectl get pods -n traefik --show-labels
  ports:
    - name: https
      port: 443
      targetPort: 8445
```

Note: the existing public Service uses the legacy `metallb.universe.tf/loadBalancerIPs` annotation; MetalLB 0.16.1's current key is `metallb.io/…`. Worth aligning the old one separately (out of scope here).

### 4.3 TLS — per-service certificates via DNS-01

Each private service gets its own `Certificate` in **its own namespace** through the existing `letsencrypt-dns` issuer, mirroring what ldtteam services already do with nginx (`cert-manager.io/cluster-issuer: letsencrypt-dns`). This avoids cross-namespace secret references (Traefik resolves `tls.secretName` within the route's namespace) and wildcard-cert duplicate/rate-limit churn.

A future simplification if service count grows: one wildcard cert + Traefik `TLSStore` default certificate per entrypoint (the v40 chart renders `TLSStore` from a `tlsStore:` values key). Not needed now; noted for later.

### 4.4 The service-owner contract (the "generic" part)

Service owners add two objects to their own repo (LSAT-style), change name/host/service, done:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: grafana-internal-tls
  namespace: ldtteam
spec:
  secretName: grafana-internal-tls
  dnsNames:
    - grafana.internal.ldtteam.com
  issuerRef:
    name: letsencrypt-dns        # verify exact ClusterIssuer metadata.name in cert-manager-extras
    kind: ClusterIssuer
---
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: grafana-internal
  namespace: ldtteam
spec:
  entryPoints:
    - internal                   # private listener only — never the public plane
  routes:
    - match: Host(`grafana.internal.ldtteam.com`)
      kind: Rule
      services:
        - name: grafana
          port: http
  tls:
    secretName: grafana-internal-tls
```

Rules for service owners:

1. Hostname is always `<service>.internal.ldtteam.com`.
2. `entryPoints: [internal]` — attaching to a public listener/gateway defeats the design.
3. TCP-only services (games, databases): same pattern with `IngressRouteTCP` on a dedicated plain-TCP entrypoint added to `ports:`; ask before adding one.
4. Future Gateway API migration maps 1:1 (HTTPRoute on an internal Gateway); today's IngressRoute is the canonical pattern because it works on the current chart and matches the existing migration direction.

### 4.5 MikroTik — cluster edge only

RouterOS config is not in Git; these are the only changes needed (verified against RouterOS 7.26 manual):

```routeros
# Defense in depth: the private pool must never be reachable from WAN.
/ip firewall filter add chain=forward dst-address=192.168.253.0/24 \
    action=drop comment="private service pool - not publicly reachable"

# Return path for home clients (preserves real client IPs in traefik logs); the
# only home range today is 192.168.178.0/24 — add one route per future VLAN, or a
# masquerade rule toward the link at the cost of client IPs.
/ip route add dst-address=192.168.178.0/24 gateway=10.254.253.2 \
    comment="home network via UDM Pro - S2S WG link 10.254.253.0/30"
```

MikroTik also owns internal-name resolution (§4.7): a single static entry answers every `internal.ldtteam.com` name to queries UDM forwards (home, source = tunnel IP `10.254.253.2`) and NetBird routes (remote peers, masqueraded as routing-peer node IPs); upstream forwarding for everything else stays as-is. Allow inbound UDP/TCP 53 from the interconnect link (`10.254.253.0/30`) and the cluster site LAN. BGP learns the pool automatically; nothing else changes (public NAT and WireGuard control VPN stay as-is).

### 4.6 NetBird routing peers (remote access)

New chart `core-charts/netbird-extras/` + ArgoCD app `core-service/templates/netbird.yaml` (destination namespace `netbird`, `CreateNamespace=true`). The control plane is the registered NetBird cloud account — nothing to operate in-cluster beyond the client itself.

DaemonSet core spec (based on the official "Deploy routing peers to a Kubernetes cluster" guide; env vars, capabilities and probes verified against it):

```yaml
# DaemonSet, nodeSelector ldtteam.com/ingress: "true", no hostNetwork (official manifest shape)
containers:
  - name: netbird
    image: netbirdio/netbird:v0.85.0   # pinned; bump deliberately
    securityContext:
      capabilities:
        add: [NET_ADMIN, SYS_RESOURCE, SYS_ADMIN]
    env:
      - name: NB_SETUP_KEY
        valueFrom: { secretKeyRef: { name: netbird-setup-key, key: NB_SETUP_KEY } }
      # NB_HOSTNAME omitted on purpose: pod names are unique per node and show up in the dashboard.
    livenessProbe / readinessProbe: exec ["netbird", "status", "--check", "ready"]
    startupProbe: exec ["netbird", "status", "--check", "startup"]   # never for liveness
```

- Setup key: create a **reusable** + **ephemeral** key in the dashboard (Settings → Setup Keys), auto-assigned to group `k8s-routing-peers`; then seal it with the repo helper and commit: `./utils/create-secret-template.sh core netbird netbird-setup-key`, answering its prompts (`1` pair, key `NB_SETUP_KEY`, then the setup key) — note the 4-argument form silently writes an empty value. Ephemeral peers are removed after 10 minutes offline; the liveness probe restarts the container and it re-registers — leave peer approval off for this flow, or approve each new peer.
- One-time in dashboard (Networking → Networks): create a Network resource `192.168.253.0/24` (CIDR type) with routing-peer group `k8s-routing-peers`, then an access policy: source = your user group, destination = that resource, TCP 443. Zero-trust default-deny means nothing is reachable until the policy exists.
- DNS for remote devices: dashboard → DNS → distribute nameserver `10.1.0.1` (MikroTik as seen from the cluster network) for domain `internal.ldtteam.com` to the user group (§4.7). Queries reach MikroTik over the overlay via a second Network resource `10.1.0.1/32` (routing-peer group) + access policy UDP/TCP 53; masquerade ON means MikroTik sees routing-peer node IPs as sources, so allow :53 from the cluster site LAN (§4.8).
- Masquerade stays at its default ON: services see the routing peer's node IP instead of the remote client IP — accepted tradeoff, and it removes any need for return routes toward NetBird peer IPs on MikroTik/UDM (§4.5 keeps only the WAN drop rule + home-subnet routes).
- Device onboarding (the "easy" part): install the NetBird app, sign in — that's it. Browsers hit real hostnames with valid Let's Encrypt certs; no config files, no port forwards, works on phones via App Store/Play Store.
- Multiple ingress-node peers advertise the same network → failover between them; node loss reschedules elsewhere and re-registers automatically.

### 4.7 DNS resolution — MikroTik static entries, single authority for internal names

The in-cluster CoreDNS resolver was dropped: name resolution lives on the MikroTik box itself, which both client planes already reach (home via the UDM domain-forward rule §4.8; remote peers over the NetBird overlay). One hand-maintained list instead of a chart + wildcard zone — and the cluster is no longer in the DNS path at all.

RouterOS (syntax verified against the RouterOS 7 CLI reference: `match-subdomain=yes` makes one entry answer every name below it, at any depth; matching is case-insensitive):

```routeros
/ip dns static add name=internal.ldtteam.com address=192.168.253.2 match-subdomain=yes \
    comment="private service plane - all *.internal.ldtteam.com -> traefik-internal"
/ip dns cache flush   # after changes; entry TTL defaults to 1d
```

One entry covers every current and future service name — adding a service touches no DNS config at all. Non-A record types for those names fall through to upstream per RouterOS semantics (no AAAA = A-only, which is what we want).

Remote plane: NetBird dashboard → DNS → distribute nameserver `10.1.0.1` for domain `internal.ldtteam.com` to the user group; plus Network resource `10.1.0.1/32` (routing-peer group) and access policy source = user group, destination = that resource, UDP/TCP 53.

**Scoped dependency, deliberate**: if the cluster is down, internal names still resolve — resolution no longer depends on k8s at all; only an interconnect/MikroTik outage breaks `internal.ldtteam.com` lookups, and that kills the data path anyway. Pointing *all* UDM DHCP at MikroTik was rejected for the same reason as before: it would turn an interconnect outage into a whole-house DNS outage. Forwarding one domain scopes the blast radius to exactly the names whose services are down anyway.

### 4.8 Home network integration (UDM Pro)

**Interconnect link.** Realized as **WireGuard site-to-site** (option 2 below): dedicated `/30` over the tunnel — `10.254.253.1` on MikroTik, `10.254.253.2` on UDM Pro; home range behind UDM: `192.168.178.0/24`. Options, in order of preference:

1. **Dedicated VLAN/trunk** on spare ports (UDM Pro has SFP+ and copper ports; MikroTik likewise): cleanest L3 path, no tunnel overhead, trivially auditable ("the interconnect VLAN").
2. **WireGuard site-to-site**: UniFi gateways support WireGuard VPN server/client per Ubiquiti's docs, and MikroTik WireGuard is mature — e.g. UDM Pro as WG server, MikroTik as client (or vice versa). Use it only if cabling between the two boxes isn't possible; adds tunnel MTU/latency overhead on every service connection.

Whatever the link: keep it private-only. Never bridge or route the whole home LAN into the cluster segment — only `192.168.253.0/24` and DNS queries for `internal.ldtteam.com` cross it.

**Routing.** UDM Pro static route (Settings → Advanced Features → Advanced Gateway Settings → Static Routes; supported on UDM Pro): destination `192.168.253.0/24`, next hop `10.254.253.1`. MikroTik side: return routes for home VLAN subnets per §4.5 (or masquerade fallback).

**DNS.** One rule on the UDM Pro (policy engine / per-domain DNS forwarding): forward all requests for `internal.ldtteam.com` to MikroTik's tunnel address `10.254.253.1`, port 53. Every home device then resolves internal names through MikroTik with zero per-device configuration — DHCP hands out UDM as DNS server as usual, which is why Fire TV sticks and TVs work without anything installed on them.

Why not UniFi's native records: they are exact-name Host (A) entries; wildcard support is not a supported feature (community reports resort to editing the gateway database). RouterOS has the same limitation, which §4.7 solves with one `match-subdomain` entry instead of a list per service — either way there is exactly one hand-maintained DNS authority. Caveat from Ubiquiti's docs: if you use UniFi **Content/Domain Filtering**, DNS inspection can bypass custom local resolution — follow their "Local DNS Resolution in Content and Domain Filtering" guidance for this domain, or exclude `internal.ldtteam.com` from filtering.

**Firewall.** UDM Pro policy: allow home VLANs → `192.168.253.0/24` port 443 (and UDP/TCP 53 to `10.254.253.1`; gateway-originated DNS forwarding is normally permitted by default — verify with your filtering rules). MikroTik: allow from interconnect/home subnets → pool `:443`, plus :53 from `10.254.253.0/30` (UDM-forwarded queries) and the cluster site LAN (NetBird path); keep the WAN→pool drop rule (§4.5).

**Device reality check.** Anything that does plain DNS + HTTPS works out of the box, including Fire TV sticks and smart TVs (apps use the system resolver and trust Let's Encrypt certs like any CA). Two honest caveats: discovery-based apps (Chromecast-style mDNS) do not cross routers/VLANs and will not auto-find these services — open them by hostname/URL instead; and devices with manually configured DNS (bypassing UDM) won't resolve internal names until they use UDM or point at MikroTik directly.

## 5. Alternatives considered

| Alternative | Verdict |
|---|---|
| Second Traefik instance ("internal" deployment) | Rejected: doubles the controller to operate/upgrade; one instance with two entrypoints gives identical isolation (separate Service, separate IP, no shared listeners). |
| In-cluster CoreDNS wildcard resolver (`.253.3`) | Dropped in favour of §4.7: the UDM domain-forward + one RouterOS `match-subdomain` entry gives the same single source of truth with one less component to run, and takes the cluster out of the DNS path entirely. Cost: internal names are hand-maintained on RouterOS — but one entry covers all subdomains, so in practice zero per-service work. |
| Point all UDM DHCP at MikroTik | Rejected: interconnect/MikroTik outage becomes whole-house DNS outage. Forwarding one domain scopes the dependency correctly (§4.7). |
| Advertise whole home LAN subnets via NetBird → MikroTik/UDM | Viable variant if you ever want printers/NAS from the road ("reach my stuff" mode): add e.g. `192.168.0.0/16` or specific VLANs as further Network resources and allow UDP/53 + service ports in policies. Bigger blast radius (any policy-approved device can pivot into the whole home LAN); policies mitigate but don't eliminate. Not the default; one resource + policy later. |
| NetBird exit node instead of routing peer | Rejected: routes *all* remote traffic through home (latency, bandwidth hairpin) and exposes everything on the node's network path, not just services. |
| Public DNS names + firewall-only protection for private services | Rejected: obscurity, not control — public zone records leak via cert transparency logs anyway; a wildcard in the public zone would make every private name publicly resolvable. |
| `.internal` TLD / private CA | Rejected: devices (phones especially) don't trust a private CA; real LE certs via DNS-01 give browser-native HTTPS with zero client config. |
| Tailscale instead of NetBird | Both do subnet routing + policies. NetBird chosen: already used at work and its cloud account is registered; same managed-control-plane ops burden, official k8s routing-peer guide, Networks model with mandatory policies. Revisit only if a hard requirement appears on the other side. |
| NetBird self-hosted control plane | Rejected for now: the cloud account is already registered and self-hosting adds management/signal/relay/coturn to operate for the same outcome. Revisit only if a hard self-hosted-control-plane requirement appears. |

## 6. Security properties ("not publicly reachable")

1. No public DNS record: `internal.ldtteam.com` resolves only via the UDM domain-forward rule to MikroTik static entries (home) and the NetBird-pushed nameserver `10.1.0.1` (remote peers); the Hetzner zone is untouched, so nothing about these names leaks to the internet.
2. No NAT rule for `192.168.253.0/24` on MikroTik, plus an explicit forward-chain drop from WAN as defense in depth; the interconnect link carries only pool traffic and DNS.
3. The internal entrypoint (`:8445`) is absent from the chart-managed public Service; only `traefik-internal` (.253.2) listens on it.
4. HTTPS-only internally; real LE certs via DNS-01 (no inbound requirement), so TLS never depends on public reachability.
5. Remote path: WireGuard overlay + Network policies; routing peer advertises only the service pool as a resource — no home-LAN pivot, no exit node.
6. Public plane unchanged — this design adds no exposure to `192.168.254.0/24`.

## 7. Rollout order

1. Interconnect: confirm or create the UDM↔MikroTik link (§4.8); record both link IPs.
2. MetalLB: add internal pool → verify MikroTik learns a `/32` for `192.168.253.2` (the existing no-selector advertisement covers it; MetalLB advertises per-service /32s, not the whole pool).
3. Traefik: add `ports.internal` + `service-internal.yaml` → `kubectl get svc -n traefik traefik-internal` shows EXTERNAL-IP `.253.2`; from a cluster node: `curl -k --resolve grafana.internal.ldtteam.com:443:192.168.253.2 https://grafana.internal.ldtteam.com/` (cert not yet issued → `-k`).
4. MikroTik DNS: add the §4.7 static entry + allow :53 (§4.8) → from a home client: `nslookup grafana.internal.ldtteam.com` returns `.253.2`; external names still resolve normally.
5. UDM Pro: static route for `192.168.253.0/24` + domain-forward rule for `internal.ldtteam.com` → from a Fire TV/laptop on any VLAN: `nslookup grafana.internal.ldtteam.com` resolves; `curl -k https://grafana.internal.ldtteam.com` reaches traefik-internal.
6. MikroTik: WAN→pool drop rule + return routes for home subnets (§4.5).
7. Pilot one service with the §4.4 contract → from a home client, `https://<svc>.internal.ldtteam.com` shows a valid cert and works in a browser/app.
8. NetBird: create setup key + Network resources (pool `/24`, MikroTik `/32`) / policies / DNS nameserver in dashboard, seal the key, deploy DaemonSet; from a phone on cellular: internal hostname works over the overlay, and `dig <svc>.internal.ldtteam.com @1.1.1.1` returns NXDOMAIN (proof of non-publicness).
9. Roll the contract out to remaining services; continue the existing nginx→Traefik migration independently.

## 8. Open items / verify in cluster & on hardware

- Interconnect (resolved): WireGuard S2S live; link `/30` = `10.254.253.1` (MikroTik) / `10.254.253.2` (UDM Pro); home range `192.168.178.0/24`. End-to-end validated by reaching a `.254.x` service over the tunnel from home.
- Home VLAN subnets (resolved): single range `192.168.178.0/24`; MikroTik return route + UDM static route/firewall allow per §7 steps 5–6 remain to be applied.
- UDM Pro: confirm per-domain DNS forwarding (policy engine) covers `internal.ldtteam.com` on your UniFi OS version; check whether Content/Domain Filtering is in use.
- Exact traefik pod labels for the `traefik-internal` Service selector (`kubectl get pods -n traefik --show-labels`).
- Exact `letsencrypt-dns` ClusterIssuer name as rendered (templates suggest `letsencrypt-dns`; confirm before writing contracts).
- MikroTik BGP import policy accepts the new prefix from ASN 64513 (should, same session as the existing pool).
- DNS targets (resolved): UDM forwards `internal.ldtteam.com` to `10.254.253.1` (MikroTik tunnel IP); NetBird nameserver + `/32` Network resource = `10.1.0.1` (MikroTik as seen from the cluster network).
- NetBird cloud free-plan user/device limits at signup time.