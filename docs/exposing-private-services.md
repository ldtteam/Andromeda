# Exposing private services — runbook

How to add a service that must be reachable from the home LAN/VLANs and the NetBird overlay only, never from the public internet. Design rationale and full topology: `private-service-exposure.md`. State below verified 2026-12-13 against cluster, MikroTik and UDM Pro.

## What already exists

| Piece | Value / state |
|---|---|
| MetalLB internal pool | `ipaddresspool/internal` (ns `metallb-system`), `192.168.253.0/24`, BGP-advertised to MikroTik (AS 64513 ↔ 64512) |
| Internal entrypoint VIP | Service `traefik-internal` (ns `traefik`), EXTERNAL-IP `192.168.253.2`, :443 → Traefik entrypoint `internal` |
| TLS | ClusterIssuer `letsencrypt-dns`; issuance for internal names verified (`grafana-internal-tls` Ready) |
| DNS wildcards (MikroTik `/ip dns static`) | `internal.ldtteam.com → 192.168.253.2` and `internal.hermans-code.com → 192.168.253.2`, both match-subdomain, ttl=60s |
| Home path | UDM Pro forwards internal domains to MikroTik tunnel IP `10.254.253.1` (interconnect /30); dig-verified from a home client for **both** domains |
| Remote path | NetBird routing-peer DaemonSet (8 nodes, selector `ldtteam.com/ingress=true`) advertises the pool; nameserver push per domain in the table below |

## Adding a service

1. Manifests live in the owning chart under `core-charts/<service>-extras/templates/` and are picked up by ArgoCD through an Application in `core-service/templates/`. Pattern to copy: `core-charts/prometheus-extras/templates/grafana-internal.yaml`.
2. One `IngressRoute` + one `Certificate`:
   - `entryPoints: [internal]` — never the public entrypoint;
   - `routes[].match: Host(\`name.internal.ldtteam.com\`)`, plus a second route per additional domain you want served;
   - `tls.secretName` from a Certificate whose `dnsNames` lists every hostname served and whose issuerRef is `letsencrypt-dns`.
3. DNS: zero work per service for domains that already have all three rows below. A brand-new domain needs all three:

   | Requirement | Where | How |
   |---|---|---|
   | Wildcard answer | MikroTik | `/ip dns static add name=<domain> address=192.168.253.2 match-subdomain=yes ttl=60s` |
   | Forward from home | UDM Pro | forward-domain rule for `<domain>` → `10.254.253.1` |
   | Resolution on remote devices | NetBird dashboard | distribute nameserver `10.1.0.1` for `<domain>` to the user group |

4. Raw-TCP (non-HTTP) services do not go through Traefik: give them their own LoadBalancer Service drawing from the internal pool, plus an exact-name MikroTik static entry pointing at that VIP (an exact match intentionally shadows the wildcard for that one name).

## Per-domain status

| Domain | MikroTik wildcard | UDM forward | NetBird DNS push | TLS issuance verified |
|---|---|---|---|---|
| `internal.ldtteam.com` | yes | yes (dig-verified) | yes (`10.1.0.1`) | yes (grafana cert Ready) |
| `internal.hermans-code.com` | yes | yes (dig-verified 2026-12-13) | **verify** — push the nameserver for this domain too if remote devices must resolve it | **verify** on first Certificate |

## Verification ladder

From a home client or workstation:

```sh
resolvectl flush-caches   # Fedora / systemd-resolved; per-OS equivalents elsewhere
dig +short <name>.internal.ldtteam.com    # expect 192.168.253.2
curl -sk https://<name>.internal.ldtteam.com/<health-path>
```

From inside the cluster (bypasses DNS entirely):

```sh
kubectl run curltest --rm -i --restart=Never --image=curlimages/curl:8.10.1 --command -- \
  curl -sk --max-time 15 --resolve <name>.internal.ldtteam.com:443:192.168.253.2 \
  https://<name>.internal.ldtteam.com/<health-path>
```

When an answer is stale or wrong, isolate layer by layer:

1. **Fresh subdomain** (`dig +short cachetest$RANDOM.internal.ldtteam.com`): bypasses every cache. `.253.2` → config fine, staleness lives in a cache; timeout/NXDOMAIN → forward path or wildcard entry broken.
2. **Direct to MikroTik** from UDM SSH: `dig +time=3 @10.254.253.1 <name> +short` — bypasses the UDM entirely.
3. **MikroTik config**: `/ip dns static print detail` — confirm `match-subdomain=yes` and no exact-name record shadowing the wildcard (exact matches win over match-subdomain).
4. **Flush order** when TTL poisoning is suspected: MikroTik (`/ip dns cache flush`) → UDM resolver restart → clients. Entries cached at ttl=1d poison the UDM and every client for a day; keep ttl=60s on static entries.

## Constraints and traps

- HTTP(S) only through the `internal` entrypoint; raw TCP per step 4 above.
- NetBird is default-deny **per Network resource** (`192.168.253.0/24`, `10.1.0.1/32`) plus access policies — not per service: a new service behind `.253.x` needs no policy change.
- Masquerade is ON on the routing peers: services see the peer's node IP as source, never the client IP.
- These names have no public DNS record; `dig @1.1.1.1 <name>` must return NXDOMAIN — a public answer means misconfiguration.
- Case study (2026-12-12): an exact-name entry plus a 1-day TTL made one service resolve to the wrong VIP for hours while fresh names worked; layers 1–4 above locate that class of bug in minutes.

## Open items

- [ ] NetBird DNS push for `internal.hermans-code.com` (remote-device resolution) — verify or add in the dashboard.
- [ ] First Certificate under `hermans-code.com`: confirm `letsencrypt-dns` completes DNS-01 for that zone.