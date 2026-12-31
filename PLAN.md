# Andromeda — Core Services Update & Security Plan

Living document. **One change at a time**: apply → verify in cluster → commit/push → mark done here.

Last updated: 2026-12-31.

## Status legend

- `[ ]` pending
- `[~]` applied locally (not yet committed/pushed)
- `[x]` done (pushed + verified in cluster)

## Verification method (2026-12-30)

Three-way check per item: repo template pin vs upstream chart `index.yaml` (latest) vs images actually
running in the cluster (`kubectl get pods -A`); vulnerabilities from OSV (api.osv.dev) + GitHub advisories
(Strimzi from strimzi.io/security). Cluster API was reachable during inventory.

## Progress log

| Date | Item | Change | Result |
|---|---|---|---|
| 2026-12-30 | S1a | sealed-secrets repoURL → bitnami.github.io | pushed 51ff7f7; verified Synced/Healthy, chart resolved from new repo, controller 0.27.0 unchanged |
| 2026-12-30 | S1b | sealed-secrets chart 2.16.0 → 2.22.0 (controller 0.41.2) | pushed 07c9475; verified Synced/Healthy rev=2.22.0, controller 0.41.2 1/1, all SealedSecrets re-unsealed successfully; keys backed up first |
| 2026-12-30 | S5 | CNPG chart 0.27.0 → 0.30.0 (operator 1.31.0) | pushed 82ea3c4; verified Synced/Healthy, operator 1.31.0 1/1 0 errors, 7/7 clusters healthy, CRDs 10→11 additive; pre-upgrade snapshots taken |
| 2026-12-30 | S7 | cert-manager chart v1.20.2 → v1.22.0 | pushed 6f60573; verified Synced/Healthy, all components v1.22.0 0 errors, 4/4 issuers True, 26 certs Ready, webhook stayed 0.10.0 |
| 2026-12-30 | S2 | ingress-nginx chart 4.7.0 → 4.15.1 (controller 1.15.1) + hook-Skip workaround | pushed f99acd5 + 77b11d6; verified Synced/Healthy rev=4.15.1, 4/4 pods v1.15.1 one per zone, allow-snippet kept, 22 ingresses intact, webhook active, Grafana 302 end-to-end |
| 2026-12-30 | S3 | traefik chart v40.2.0 → 43.4.0 (controller v3.7.1 → v3.8.3) | pushed c2325aea8; verified Synced/Healthy rev=43.4.0, 3/3 pods v3.8.3 0-restart on 3 zones, Gateway Accepted/Programmed, public LB answers, Services+IngressRoutes intact; surfaced Gateway-API v1.5.1 < v1.7.0 gap (O8 → M11) |
| 2026-12-30 | S2-followup | maven.parchmentmc.org restored (S2 regression): annotations-risk-level=Critical + selfHeal on ingress app | pushed c51de7a + 4d3e6a8; verified 0 snippet-rejection errors (90s, 4 pods), both server_name blocks live in nginx config (was 0 refs), real Let's Encrypt cert served (was Fake Cert), request forwards HTTP 302 |
| 2026-12-30 | M11 | Gateway API CRDs v1.5.1 → v1.7.1 (experimental channel, CRDs+VAPs) | pushed 1295fa8; app Synced/Healthy; tcproutes/tlsroutes/udproutes now serve v1 → traefik O8 watch errors cleared (0 in 3 min, 3/3 pods, no restart); Gateway still Programmed |
| 2026-12-31 | S6-S3 | strimzi operator 1.0.1 → 1.4.0 (targetRevision) | pushed be78c42; verified Synced/Healthy rev=1.4.0, operator 2/2 pods 1.4.0 0-restart; CRDs intact (4 briefly OOS post-apply — normalization drift, self-resolved, no churn) |
| 2026-12-31 | S6-chart | auth chart kafka-cluster.yaml → Strimzi 1.4.0 CRD schema (drop CR replicas/storage + knpool clusterRef) | pushed 6c460e8 (ldtteam/authentication) → v0.5.310 published 16:18:49Z; render dry-run "unchanged" vs live CRDs; donator-auth-ha Synced/Healthy rev=0.5.310 |
| 2026-12-31 | S6-escape | Kafka clean rebuild 4.3.2 (stale clusterId volumes) + PVC prune-guard annotations | 3/3 brokers Ready=True 4.3-IV0 0-restart; services/entity-operator healthy; auth service reconnected; PVC annotations survive operator reconciles |
| 2026-12-31 | S8 | kube-prometheus-stack 80.4.1 → 96.13.1 | pushed e3a0031; Synced/Healthy; Grafana 13.4.1 (health + OAuth 302 live), Prometheus 3.17.0, Alertmanager 0.35.1; O2 grafana RWO deadlock fixed via pod handoff; found: prometheus storageSpec key never applied (emptyDir) + thanosRuler never enabled (=O5 root cause) |
| 2026-12-31 | S4 | ArgoCD chart 7.7.1 → 10.20.15 (v2.13.0 → v3.6.7; Dex 2.46.1, redis-ha 8.6.4, haproxy 3.3.10) | pushed 2e8cb18; Synced/Healthy, all components v3.6.7, 22 advisories cleared (2 CRITICAL incl. live GHSA-786q), tracking=annotation (O9 PVC-prune class fixed), single-redis orphan deleted; haproxy immutable-selector delete+recreate incident resolved (redis restored, ArgoCD adopted); donator-auth/ldtteam-firefly absence = external migration (not fallout); SSO/logs/admin-RBAC manual checks pending |
| 2026-12-31 | S2-followup | Remove ArgoCD hook-Skip admission workaround (unblocked by S4/3.6.7) | pushed 4303f40; ingress app re-synced — admission-create/patch PreSync hooks ran clean (23 s, no deadlock); webhook+cert unchanged (valid to 2123); user granted manual confirmations (SSO/logs/admin-RBAC all work on 3.6.7) |

---

## Phase 0 — Broken now

### S1 · sealed-secrets — chart repo moved; app cannot reconcile `[x]`

- Pin: `core-service/templates/sealed-secrets.yaml:15` (repoURL), `:17` (targetRevision `v2.16.0`)
- Running: controller **0.27.0** (kube-system); ArgoCD app health **Unknown**
- Problem: `https://bitnami-labs.github.io/sealed-secrets` returns **404** — project moved to
  `github.com/bitnami/sealed-secrets` (June 2026, issue #1982). ArgoCD error:
  `failed to fetch https://bitnami-labs.github.io/sealed-secrets/index.yaml : 404 Not Found`.
  Controller is frozen at 0.27.0; nothing can rotate or update it.
- Advisory at 0.27.0: **GHSA-465p-v42x-3fmj** (MODERATE — Rotate API allows scope widening from
  namespace-wide to cluster-wide), fixed 0.36.0.

Steps:

- [x] **S1a** — repoURL → `https://bitnami.github.io/sealed-secrets` (verified live: index reachable,
  chart 2.16.0 still present). Pushed as 51ff7f7, verified 2026-12-30: app `Synced/Healthy`, error
  condition cleared, `status.sync.revisions` = `[v2.16.0, 51ff7f7…]` — chart resolved from the new
  repo at the same version; controller pod untouched (0.27.0, 1/1, no restart). Content-neutral as intended.
- [x] **S1b** — targetRevision `v2.16.0` → `2.22.0` (controller **0.41.2**, OSV clean). Fixes
  GHSA-465p-v42x-3fmj. Pushed as 07c9475, verified 2026-12-30: app `Synced/Healthy` rev=2.22.0,
  controller pod 0.41.2 1/1 (0 restarts), and every SealedSecret re-unsealed successfully with the
  pre-existing keys (0.41.2 is backward compatible with 0.27.0-era keys — no re-seal needed).
  Key backup taken **before** the upgrade: all 34 key secrets exported to
  `~/andromeda-backups/sealed-secrets-keys-2026-12-30.yaml` (chmod 600,
  sha256 e3b076f71c7a116563ceb75d80509dbad26f416e49f100940b9321a8ab307877); the daily
  `backup-masterkey` cronjob (Backblaze `ldtteam-key-backup`) verified successful
  2026-12-30T01:00:11Z. Keep an off-machine copy of the backup file (password manager /
  encrypted storage) — never commit it.
- Verify after each: app `Synced/Healthy`; after S1b controller pod runs 0.41.2; existing SealedSecrets
  still decrypt (controller upgrade is backward compatible — no re-seal needed; verify one decrypts).

---

## Phase 1 — Security-critical updates

### S2 · ingress-nginx — controller 1.8.0 carries a CRITICAL RCE `[x]`

- Pin: `core-service/templates/ingress.yaml:18` → chart `4.7.0`; running controller **v1.8.0**
- Target: chart **4.15.1** → controller **1.15.1** (10 known vulns, none CRITICAL/HIGH)
- Advisories at 1.8.0 (21 total, OSV):
  - **CRITICAL** GHSA-mgvx-rpfc-9mpv — admission controller RCE escalation (fixed 1.11.5 / 1.12.1)
  - **HIGH** GHSA-5wj4-wffq-3378 + GHSA-fp9f-44c2-cw27 — annotation injection → arbitrary command
    execution, the CVE-2025-1974 class (fixed 1.9.0)
  - **HIGH** config injection via `auth-tls-match-cn`, `auth-url`, `mirror` annotations (fixed 1.11.5 / 1.12.1)
  - **HIGH** injection via `auth-method` annotation and `rules.http.paths.path` (fixed 1.13.7 / 1.14.3)
  - **MODERATE** auth-secret file path traversal (fixed 1.11.5 / 1.12.1); resource-allocation DoS (fixed 1.13.7 / 1.14.3)
- Context: nginx still fronts Grafana and others while the Traefik migration is in progress
  (`docs/private-service-exposure.md`).
- Pushed as f99acd5 (bump) + 77b11d6 (admission-hook deadlock workaround), verified 2026-12-30:
  app `Synced/Healthy` rev=4.15.1; controller **4/4 pods v1.15.1** (0 restarts), one per zone
  (titawin/adhil/nembus/veritate); ConfigMap keeps `allow-snippet-annotations: "true"`; 22 ingresses
  intact (the backup snapshot's 34 was a flaky `kubectl -A` duplicate-read artifact — confirmed 22 by
  a per-namespace sum + direct per-ingress queries); `discord-redirect-ingress` snippet preserved
  (maven.parchmentmc.net/.org); admission webhook VWC + cert intact and active; service LB
  192.168.254.1; Grafana answers end-to-end through the new controller (HTTP 302, 0.1s). Controller
  logs clean — only expected Rancher watch-connection timeouts + the pre-existing `patreon-tls` (O7).
- Notes:
  - **(a) `controller.allowSnippetAnnotations: true` kept explicit.** Chart 4.7.0 hardcodes
    `allow-snippet-annotations: "true"` into the controller ConfigMap; 4.15.1 flips the default to
    `false`, so without the override the key vanishes and `discord-redirect-ingress` (which uses
    `nginx.ingress.kubernetes.io/configuration-snippet`) silently breaks. Upstream
    kubernetes/ingress-nginx#11084: "Disabled is default." **Cleanup: review/remove the snippet in
    `discord-redirect-ingress` long-term, then drop this override.**
  - **(b) ArgoCD 2.13 admission-hook deadlock → `hook: Skip` workaround (TEMPORARY).** ArgoCD 2.13
    deadlocks on the ingress-nginx `admission-create` PreSync hook Job (it completes and is deleted by
    the `hook-succeeded` policy before ArgoCD registers completion → the sync waits forever). Known
    upstream: kubernetes/ingress-nginx#14004 (exact scenario), argoproj/argo-cd#6880 (`version:2.13`,
    closed — fix "expected to ship with 3.0"), argoproj/argo-cd#21055 (`version:2.14`); chart PR
    kubernetes/ingress-nginx#13483 closed unmerged. Applied the official ArgoCD workaround
    `controller.admissionWebhooks.annotations: argocd.argoproj.io/hook: Skip` → ArgoCD skips the hook
    jobs; webhook config + cert stay (cert valid to 2123-05-07). Chosen over disabling
    `admissionWebhooks` (loses the validation guardrail) or reverting (leaves the CRITICAL unpatched).
    **Removed 2026-12-31 (commit `4303f40`) once S4/ArgoCD 3.6.7 landed the root-cause fix.** The
    ingress app re-synced and ran the `admission-create`/`admission-patch` PreSync hooks for real —
    completed in 23 s with no deadlock (the 2.13 hang is gone); webhook config + cert unchanged
    (valid to 2123-05-07), controller 4/4, app Synced/Healthy.
  - **(c) Per-zone anti-affinity rollout drain.** Controller podAntiAffinity is `required` per zone →
    max 1 controller pod/zone; 4 zones × 2 ingress-labeled nodes → ceiling of 4 (= HPA max). During
    the rollout, surge pods couldn't schedule while old v1.8.0 pods held their zones
    (`FailedScheduling … pod anti-affinity rules`); it looked deadlocked but **drained on its own** as
    old pods terminated sequentially (maxUnavailable=1 — `4ft7v` then `lrlxh` each freed their zone for
    the next v1.15.1 pod). First real controller rollout since install (4.7.0 started from zero pods).
    **Expect the same slow drain on future controller bumps — let it drain; don't force-delete pods.**
  - **(d) maven.parchmentmc.org outage — S2 regression, FIXED 2026-12-30.** After S2 the controller
    v1.15.1 refused to load `parchment-maven-proxy/discord-redirect-ingress` (hosts
    maven.parchmentmc.net/.org): `invalid ingress configuration — annotation group ConfigurationSnippet
    contains risky annotation`. nginx then served its default "Fake Certificate" and did not route.
    Root cause: controller v1.12.0 lowered the default `annotations-risk-level` Critical→High, and
    `configuration-snippet` is Critical-risk → rejected. Note (a)'s `allow-snippet-annotations: true`
    is necessary but NOT sufficient — the risk-level gate is separate. Fix (pushed + verified):
    `c51de7af35` adds `controller.config.annotations-risk-level: "Critical"`; `4d3e6a88c2` adds
    `selfHeal: true` to the ingress Application — without it ArgoCD skipped the auto-sync ("selfHeal
    disabled and sync caused by object update": the app-of-apps parent edits valuesObject in place,
    chart revision unchanged → treated as object-update drift, never applied). Verified: 0 rejection
    errors (90s, all 4 pods); live nginx config has both server_name blocks (was 0 refs); external
    probe serves the real Let's Encrypt maven-tls cert (CN=maven.parchmentmc.net); request forwards
    (HTTP 302, clean TLS handshake). Standing effect: the ingress app now self-heals (manual edits to
    its resources auto-revert).

### S3 · Traefik — 45 advisories at 3.7.1, incl. 2 CRITICAL auth bypasses `[x]`

- Pin: `core-service/templates/traefik.yaml:23` → chart `v40.2.0`; running **v3.7.1**
- Target: chart **43.4.0** → **v3.8.3** (OSV: clean)
- Advisories at 3.7.1 (45 total, OSV):
  - **CRITICAL** GHSA-cxjq-mrr5-89rv — auth bypass via path traversal in ReplacePathRegex (fixed 3.7.7)
  - **CRITICAL** GHSA-qqjf-53cj-pwvv — HTTP/3 backend NTLM connection reuse (fixed 3.7.13)
  - **HIGH** GHSA-8rxv-jg7p-wvg3 RewriteTarget path-traversal auth bypass (3.7.8); GHSA-9cr8-q42q-g8m7
    HTTP/3 mTLS bypass (3.7.3); GHSA-f52w-8j3h-j724 request-target smuggling (3.7.13);
    GHSA-fgjj-px3w-67xx Gateway route identity collision → cross-namespace backend hijack (3.7.10);
    GHSA-hrpp-p4fc-wwf8 ForwardAuth NTLM impersonation (3.7.16); GHSA-w4v4-9rw7-5326 request smuggling (3.7.13);
    GHSA-v67p-phpq-fc8x header-sanitization trailer bypass (3.7.13); GHSA-xf64-8mw2-4gr2 StripPrefix auth bypass (3.7.3);
    GHSA-3ccp-42pg-hgv6 cross-user response poisoning via CONNECT (3.7.9)
  - **MODERATE** cluster of 2026 cross-namespace / ForwardAuth / SNICheck bypasses (fixed 3.7.3–3.7.13)
- Caution: chart 40 → 43 is a big jump — diff rendered manifests before syncing (values keys may have
  moved). `allowCrossNamespace: true` widens the cross-namespace surface these GHSAs target; the bump
  fixes the bypasses.
- Verify after: traefik pod `v3.8.3`; Gateway/IngressRoute routes unchanged; internal 8445 plane still answers.
- Pushed as c2325aea8 (traefik.yaml only, +1 −1: `targetRevision: v40.2.0` → `43.4.0`), verified
  2026-12-30: app `Synced/Healthy` rev=43.4.0; **3/3 pods v3.8.3** (0 restarts) on 351/451/550
  (titawin/adhil/nembus — 3 distinct zones); Gateway `traefik-gateway` Accepted=True Programmed=True
  (address 192.168.254.2); public LB 192.168.254.2:443 answers (404 for an unrouted host = traefik
  serving); Services intact (`traefik` LB 80/443 → 192.168.254.2; `traefik-internal` LB 443→8445 →
  192.168.253.2); IngressRoutes present (2: hermans-code-usenet-internal, grafana-internal);
  ServiceMonitor `jobLabel` dropped by the chart as expected (selector intact) — re-check any
  job-filtered dashboards. Internal 8445 plane is not externally probeable from the workstation
  (no WAN NAT on 192.168.253.2); its entrypoint is configured, pods ready, logs clean on it.
- Notes:
  - **(a) Render diff 40.2.0 → 43.4.0 (production values) was additive-only.** image v3.7.1→v3.8.3;
    NEW namespaced Role/RoleBinding (traefik reads its own pod → OpenTelemetry attrs); ClusterRole
    **dropped** cluster-wide `pods get` (least-privilege) and **added** read-only list/watch on
    `certificates.k8s.io/clustertrustbundles` + `listenersets` (Gateway-API resources 3.8 uses);
    +3 Deployment args (`providers.kubernetesgateway.gatewayClass=traefik`;
    `requestAcceptGraceTimeout=5s` on web/websecure → graceful drain, fewer dropped conns on rollout);
    ServiceMonitor default `jobLabel: traefik` removed; version/chart labels. **All 24 config flags
    preserved, no values key moved, no resource removed.**
  - **(b) Pin `43.4.0` (no `v`).** The traefik helm index contains zero v-prefixed versions; the old
    `v40.2.0` resolved via ArgoCD/helm semver v-prefix normalization. The new pin uses the exact
    index string (boring/safe; both forms would resolve).
  - **(c) Smooth rollout.** 3 replicas < 4 zones → a free zone for the surge pod → no anti-affinity
    contention (contrast S2's 4-in-4 drain). ~100 s total.
  - **(d) Finding → O8 / M11.** All 3 pods log every ~1–2 s `ERR Cannot list or watch *v1.TCPRoute …
    install the Gateway API CRDs v1.7.0 or later (get tcproutes.gateway.networking.k8s.io)`.
    Traefik 3.8.3's experimental kubernetesgateway provider requires Gateway API CRDs ≥ v1.7.0; this
    cluster pins v1.5.1 (its `tcproutes.gateway.networking.k8s.io` CRD serves only `v1alpha2`).
    **Non-fatal**: zero gateway-group TCPRoute/UDPRoute/TLSRoute objects exist, Gateway is Programmed,
    the public plane answers, traefik.io routing is unaffected — it is watch-setup noise plus a
    version-gap signal. Likely surfaced by the bump (3.8.3 raised the floor; `experimentalChannel`
    was already enabled in 40.2.0), but pre-upgrade pod logs were not captured, so 3.7.1's state is
    unconfirmed. Fix = **M11** (Gateway API CRDs v1.5.1 → v1.7.1). Do **not** revert S3 for this.

### S4 · ArgoCD — 22 advisories at 2.13.0, incl. 2 CRITICAL; only 3.x clears them `[x]`

- Pin: `core-service/templates/argocd.yaml:19` → chart `7.7.1`; running **v2.13.0**
  (+ Dex 2.41.1, redis-ha 7.0.11/7.2.4, haproxy 2.9.4)
- Target: chart **10.20.15** → **v3.6.7** (OSV: no CRITICAL/HIGH under the v3 module path)
- Why not a small 2.x bump: the 2.13 chart line stops at 2.13.4 (chart 7.7.23) and the 2.14 line at
  2.14.11 (chart 7.9.1) — the CRITICAL fixes (2.13.8 / 2.13.9) and the webhook-DoS fixes (2.14.20)
  are unreachable via any 2.x chart. The AppProject-bypass and repo-server command-injection fixes
  exist **only** in 3.3.15+. Only the 3.x chart line clears all 22.
- Advisories at 2.13.0 (22 total, OSV):
  - **CRITICAL** GHSA-2hj5-g64g-fp6p — XSS on repositories page (fixed 2.13.8)
  - **CRITICAL** GHSA-786q-9hcg-v9ff — Project API Token exposes repository credentials
    (fixed 2.13.9) — you store GHCR creds via `core-charts/argocd-extras`, so this is live exposure
  - **CRITICAL** GHSA-fmxq-cgp8-87wp — AppProject destination/resource restrictions bypassed via
    PreDelete/PostDelete hooks (fixed 3.3.15+)
  - **HIGH** unauth DoS via malformed Bitbucket / Azure DevOps / Gogs webhooks (fixed 2.14.20 / 3.0.19 / 3.1.8)
  - **HIGH** GHSA-j6cw-g6p4-7hch — repo-server command injection via SSH SOCKS5 proxy URL (fixed 3.3.15+)
  - **HIGH** GHSA-h98r-wv3h-fr38 — stored XSS in app-link annotations → developer-to-admin escalation (3.2.12+)
  - **MODERATE** secret values not scrubbed from patch errors (fixed 2.13.4); repo-credentials race crash
  - GO-2026 ServerSideDiff secret-extraction family (fixed 3.2.11 / 3.3.9+)
- Bundled fixes that come with the chart bump:
  - Dex 2.41.1: GO-2024-2476 (serves deprecated TLS 1.0/1.1 + insecure ciphers)
  - redis-ha 7.2.4/7.0.11: predate Oct-2025 Lua RCE fixes (CVE-2025-49844 / -46817 / -46818) and
    CVE-2025-32023 (fixed 7.2.10) — verify subchart versions after the bump
- **Mapped 2026-12-31 (docs-checked). Decisions: RBAC = 3.0 default (no inheritance flag);
  tracking = annotation (default).** In-place on Andromeda — no staging exists (prod cluster;
  the "test in staging" caution is unfulfillable), so backup+rollback instead. Pre-upgrade backup
  taken: `~/andromeda-backups/argocd-s4-pre-20261231-191413/` (128 Applications, 6 AppProjects,
  secrets/configmaps/workloads, sha256sums, chmod 700).
- Doc findings (2.13→2.14 + 2.14→3.0 upgrade guides + RBAC docs) assessed against this install:
  - Tracking `resourceTrackingMethod` unset → annotation default lands → **structurally fixes the
    O9 PVC-prune class** (Strimzi label propagation no longer grants tree membership). No external
    `instance`-label dependency in the repo. Orphan edge-case on first sync: verify + explicit sync.
  - RBAC: policy.csv grants `applications, *` (bare `*` action, NOT bare `update`/`delete`), so the
    fine-grained inheritance change (which targets bare `update`/`delete`) likely does NOT affect us.
    Chose 3.0 default (no flag). Verify admin sub-resource ops post-upgrade; contingency: add
    `update/*` grants or set `server.rbac.disableApplicationFineGrainedRBACInheritance: "false"`.
  - Logs RBAC enforced by default: policy.csv already grants explicit `logs, *` to every actor → covered.
  - Dex RBAC subject `sub` → `federated_claims.user_id`: we use email + group subjects (match the
    new scheme) → verify SSO login post-upgrade.
  - No legacy repo config in argocd-cm (`[, , ]`); repos already Secrets. Zero ApplicationSets.
    No ApplyOutOfSyncOnly apps. No CRDs w/ deprecated `preserveUnknownFields`. No notification
    templates → health-persist flag not needed. No `null` values in valuesObject (Helm 3.17 safe).
- Extra findings: `applicationSet.replicaCount` is a dead key in BOTH 7.7.1 and 10.20.15 (silent
  drop; appset ran 1 replica all along) → removed (valid key is `applicationSet.replicas`; zero
  appsets → no HA need). Single `argocd-redis` 7.0.11 is dead weight (components use redis-ha
  haproxy `:6379`) → upgrade prunes it; verify redis-ha ≥ 7.2.10 (CVE-2025-49844/-46817/-46818,
  CVE-2025-32023) + Dex GO-2024-2476 fix. Pre-existing non-Synced (NOT upgrade fallout): fileshare
  Unknown (O4), ldtteam + parchment-versioning OutOfSync (O3). `exec.enabled` + broad exec RBAC
  remains separate hardening (C1).
- Changes (one commit, `core-service/templates/argocd.yaml`): `targetRevision` 7.7.1 → 10.20.15;
  removed dead `applicationSet` block. No RBAC flag added; tracking left unset (= annotation).
- Execute: backup (done) → pre-push render check → commit+push → old 2.13 controller applies the
  3.6.7 manifests → components roll → verify (images v3.6.7, redis-ha ≥ 7.2.10, single redis gone,
  all child apps Synced, tracking-id annotations appear, SSO + logs + admin RBAC intact,
  GHSA-786q closed) → rollback = git revert (manual `helm template` 7.7.1 + `kubectl apply -n argocd`
  if the broken ArgoCD can't sync the revert).
- **Landed 2026-12-31, commit `2e8cb18` (pushed). Verified in-place:** app `Synced`/`Healthy`; all
  components `quay.io/argoproj/argocd:v3.6.7` (server ×3, application-controller, repo-server ×3,
  applicationset, notifications); Dex `v2.46.1` (GO-2024-2476 closed); redis-ha `8.6.4-alpine`
  (≥ 7.2.10 → CVE-2025-49844/-46817/-46818/-32023 closed); haproxy `3.3.10-alpine`. Tracking-id
  annotations present on all core workloads → annotation-based tracking live (O9 PVC-prune class
  structurally fixed; strimzi app still tracks its operator — no orphaning). Untracked single-redis
  orphan (`argocd-redis` 7.0.11 deploy+svc, Helm chart 5.34.6 leftover, zero references) deleted.
  All 22 advisories cleared incl. the live GHSA-786q exposure. Pre-existing non-Synced unchanged:
  fileshare Unknown (O4), ldtteam + parchment-versioning OutOfSync (O3).
- **Incident (resolved mid-rollout):** chart 10.20.15's redis-ha subchart adds `component: haproxy`
  to the haproxy Deployment's immutable selector → ArgoCD stuck patch-looping (`spec.selector:
  Invalid value … field is immutable`). Fix = delete + recreate haproxy; the manual recreate (chart
  render, real release `argocd`) briefly dropped redis (repo-server render DeadlineExceeded), then
  the controller recovered and **adopted** haproxy (added its tracking annotation) → `Synced`.
- **Side finding — NOT upgrade fallout:** `donator-auth` + `ldtteam-firefly` Application CRs are
  absent (namespaces empty). External migration: `donator-auth-ha` (Strimzi Kafka `auth-comms`
  4.3.2, rebuilt in S6) is Synced/Healthy in `minecolonies-donator-auth`; the ldtteam app-of-apps
  OutOfSync is pre-existing (O3). This commit touched only `argocd.yaml`; the argocd app does not
  manage ldtteam's child Applications, so it cannot have pruned them.
- **Manual confirmations GRANTED 2026-12-31:** user logged in via SSO (Dex) and completed all
  needed admin operations — SSO, logs RBAC, and admin sub-resource delete/update all work on
  3.6.7 (RBAC-default decision holds; contingency not needed). S2's `hook: Skip` workaround is
  accordingly **removed** (commit `4303f40`, note (b)): the admission hooks ran cleanly on 3.6.7.

### S5 · CloudNativePG — CRITICAL metrics-exporter RCE at 1.28.0 `[x]`

- Pin: `core-service/templates/cloudnative-pg-operator.yaml:20` → chart `0.27.0`; running **1.28.0**
- Target: chart **0.30.0** → **1.31.0** (OSV: clean)
- Advisory: **CRITICAL** GHSA-423p-g724-fr39 — metrics exporter allows privilege escalation to
  PostgreSQL superuser and OS RCE (fixed 1.28.3 / 1.29.1). You run
  `monitoring.podMonitorEnabled: true`, so the exporter is deployed.
- Pushed as 82ea3c4, verified 2026-12-30: app `Synced/Healthy` rev=0.30.0; operator pod 1.31.0
  1/1 (0 restarts, 0 log errors); all 10 installed CRDs preserved + `databaseroles` added
  (11 total, v1 served+storage — rendered chart diffed against the cluster *before* push);
  all 7 CNPG clusters in `minecolonies-donator-auth` healthy (3/3, incl. wolverine); PodMonitor
  present. Pre-upgrade snapshots: CRDs + cluster CRs →
  `~/andromeda-backups/cnpg-crds-before-2026-12-30.json` / `cnpg-clusters-2026-12-30.yaml`
  (chmod 600).
- Notes: (a) brief `OutOfSync/Missing` window (~2–3 min) during rollout = CRD apply + ArgoCD
  status settle; settled clean. (b) Source 2 (`artifacts.git` @ HEAD) drifts with upstream, but
  its `kustomization` pins the 6 enabled catalogs — bullseye catalogs are staged upstream, not
  enabled; app stays Synced. (c) Operator restarts (384/219d) root-caused: API-server lease
  renewal timeouts → "leader election lost" → exit(1) by design; infra-side, pre-existing,
  unrelated to this bump — tracked as O6.

### S6 · Strimzi — HIGH mTLS CA-chain flaw + cross-namespace advisories at 0.49.1 `[x]`

- Pin: `core-service/templates/strimzi.yaml` → chart `1.4.0`; running operator **1.4.0** (2/2 pods)
  with `watchAnyNamespace: true`
- Broker: **Kafka 4.3.2**, pinned in the auth chart (`kafka.version`); CR `Ready=True`,
  `kafkaVersion=4.3.2`, `kafkaMetadataVersion=4.3-IV0`, 3/3 brokers + entity-operator, 0 restarts
- Advisories affecting 0.49.1:
  - **HIGH** CVE-2026-27134 — all CAs of a multi-CA chain trusted for mTLS auth (≥0.49.0; fixed 0.50.1/0.51.0)
  - **MODERATE** CVE-2026-27133 — same CA-chain issue in Connect/MirrorMaker2 targets (≥0.47.0; fixed 0.50.1)
  - **HIGH** CVE-2026-55225 — cross-namespace privesc via `entityOperator.watchedNamespace`
    (≤1.0.0; fixed 1.0.1/1.1.0) — directly relevant with `watchAnyNamespace: true`
  - **MODERATE** CVE-2026-55226 — Entity Operator keeps rights of both sub-operators (fixed 1.0.1/1.1.0)
  - **MODERATE** GHSA-97gx-2h3j-xxp4 — cross-namespace Connect REST API access (≤1.3.1; fixed 1.4.0)
  - **MODERATE** GHSA-mh47-7843-39r6 — Cruise Control secret contents in error messages (≥1.0.0; fixed 1.4.0)
  - HTTP Bridge plaintext-key logging GHSA-p9pv / GHSA-g27x (fixed 1.4.0) — only if a Bridge is deployed
  - (CVE-2025-66623, HIGH, already fixed in your 0.49.1 ✓)
- **Done 2026-12-31**, staged: 0.49.1 → 1.0.1 (Stage 2, 2026-12-30, 101361b — last operator line
  for Kafka 4.1.x/4.2.0) → 1.4.0 (Stage 3, 2026-12-31, be78c42; multi-version jump allowed).
  Verified: strimzi app Synced/Healthy rev=1.4.0; operator 2/2 pods 1.4.0 ready 0-restart; Kafka
  Ready=True 4.3.2/4.3-IV0; no CRD breakage (4 CRDs briefly OutOfSync post-apply — normalization
  drift, self-resolved, no repeat churn). Only one Kafka cluster exists cluster-wide (blast radius
  was this one).
- **1.4.0 CRD breaking change (found during Stage 3)**: the v1 CRDs dropped `spec.kafka.replicas`,
  `spec.kafka.storage` and `KafkaNodePool.spec.clusterRef` — same apiVersion, different schema, so
  it breaks silently on the operator bump (strict decoding rejects the old spec). The operator also
  strips those fields from existing CRs (generation bump → permanent app drift; the app has no
  `selfHeal`, so it never auto-resynced — same pattern as S2-followup). Fixed cross-repo:
  `ldtteam/authentication` 6c460e8 — kafka-cluster.yaml renders the 1.4.0 spec (pool owns
  replicas/storage; pool attaches via the `strimzi.io/cluster` label) → published **v0.5.310**
  (2026-12-31T16:18:49Z, CI healthy again — 3 min end-to-end); render verified with
  `kubectl apply --dry-run=server` against the live CRDs ("unchanged"); donator-auth-ha now
  Synced/Healthy rev=0.5.310.
- **Escape hatch executed** (user-authorized, 2026-12-31): the 4.2.0→4.3.2 roll was interrupted by
  the PVC prune (O9) — volumes kept a stale KRaft clusterId
  (`Invalid cluster.id … Expected xOa3kGT3SbyUBB9wcDkTtQ, but read zN3vFvPhS6SwW8YQZ2df2A` →
  CrashLoopBackOff). Clean rebuild: snapshot → delete CR+pool+PVCs → re-apply fixed 1.4.0-format
  CRs → operator rebuilt 3 fresh 4.3.2 brokers in ~2 min. Kafka is ephemeral message brokering;
  data loss acceptable/app-approved (auth service reconnected; membership-state sync heals missed
  events by design). Backups: `~/andromeda-backups/strimzi-s6-stage3-pre-20261231-164309/` and
  `strimzi-s6-stage3-escape-20261231-170055/` (sha256-recorded).
- **PVC prune mechanism (O9)**: ArgoCD injects `argocd.argoproj.io/instance` into every resource it
  applies; the Strimzi operator propagates CR labels to PVCs (re-applies on every reconcile) → PVCs
  join the app's resource tree but are absent from the desired manifest → pruned on every revision
  sync (happened 2026-12-30T23:50:31Z, mid the v0.5.309 sync window). Documented ArgoCD failure
  mode ("resources you never put in Git get pruned — label tracking + instance label set by an
  operator"). Fix: per-PVC annotations `argocd.argoproj.io/sync-options: Prune=false` +
  `argocd.argoproj.io/compare-options: IgnoreExtraneous` — verified surviving operator reconciles;
  app Synced/Healthy. **Caveat**: any future broker roll creates un-annotated PVCs → re-annotate
  right after (one-line `kubectl annotate`). Longer-term option: `automated.prune: false` on the
  app (LSAT) — needs a user decision. Other labeled PVCs cluster-wide are chart-rendered (in
  desired manifests → safe).

### S7 · cert-manager — HIGH DNS01 policy bypass at 1.20.2 `[x]`

- Pin: `core-service/templates/cert-manager.yaml:20` → chart `v1.20.2`; running **v1.20.2**
- Target: chart **v1.22.0** (OSV: clean)
- Advisory: **HIGH** GHSA-8rvj-mm4h-c258 — direct ACME Challenge resources can bypass Issuer DNS01
  solver policy and use ClusterIssuer DNS01 solvers (fixed 1.19.6 / 1.20.3). You run DNS01 solvers
  (Cloudflare for parchmentmc, Hetzner webhook) — in scope.
- Pushed as 6f60573, verified 2026-12-30: app `Synced/Healthy` rev=v1.22.0; controller/
  cainjector/webhook all v1.22.0 1/1 (fresh pods, 0 restarts); controller log 0 errors;
  4/4 ClusterIssuers True; 26 certificates Ready. Pre-push render diff: the 6 CRDs identical
  to installed (v1, no schema drift); values keys present (`config.enableGatewayAPI` dropped
  from chart values — enabled by default since 1.15, helm ignores unknown keys; controller
  starts clean). Source 3 (hetzner webhook, floating `0.*`) stayed at 0.10.0 — no piggyback.
  Snapshots: `~/andromeda-backups/cm-{state,crds-before}-2026-12-30.json` (61 items + 6 CRDs).
- Finding: `patreon-tls` (chiselsandbits-patreon-redirector) `Ready=False` — "Issuing
  certificate as Secret does not exist"; pre-existing (66d), external repo, unrelated → O7.

### S8 · kube-prometheus-stack — Grafana 12.3.0 carries 3 HIGHs `[x]`

- Pin: `core-service/templates/prometheus.yaml:20` → chart `96.13.1`; running Grafana **13.4.1**,
  Prometheus **3.17.0**, Alertmanager **0.35.1**, k8s-sidecar 2.20.1
- Target: chart **96.13.1** → Grafana **13.4.1**, Prometheus **3.17.0**, Alertmanager **0.35.1**,
  Thanos **0.42.5** (Thanos 0.40.1/0.42.5 and Alertmanager 0.29.0 are OSV-clean today)
- Advisories at Grafana 12.3.0:
  - **HIGH** GHSA-f74p-cwhp-x2wx — Loki datasource `callResource` path traversal (fixed 12.3.7) —
    you proxy Loki into Grafana via alloy; in scope
  - **HIGH** GHSA-3w66-95m3-8jxg — pre-auth DoS in public-dashboard query handler (fixed 12.3.7)
  - **HIGH** GHSA-9g84-39mm-q4p3 — geomap XYZ tile layer bug (fixed 12.4.4)
  - plus ~40 legacy/low advisories (2024 XSS/leak batch) — all cleared by 13.4.1
- Prometheus 3.8.0: 2 advisories (web-UI stored XSS; remote-read DoS via crafted snappy) — 3.17.0
  leaves 1 low.
- **Done 2026-12-31**: pushed e3a0031; app Synced/Healthy rev=[96.13.1, e3a0031]. Verified:
  Grafana `13.4.1-distroless` 3/3 (`/api/health`: database ok, version 13.4.1); GitHub OAuth live
  (`/login/github` → 302 github.com, client_id Ov23liCjjnStcO8EzdfP); Alertmanager
  `v0.35.1-distroless`; Prometheus `v3.17.0-distroless`; sidecar k8s-sidecar 2.20.1 (dashboards).
  Render pre-checked with the app's valuesObject (all keys intact). Chart 97.3.1 also exists
  (published after the 2026-12-30 research) — stuck with 96.13.1 per plan.
- **O2 resolved during the bump** — the grafana rollout deadlocks on its RWO PVC (3Gi longhorn):
  the surge pod lands on a different node than the volume-holding pod → `Multi-Attach error` →
  permanent Init hang (signature: `Init:0/1`, no Container ID, no image events). Fix: delete the
  pod holding the volume — the attach controller's event-driven retry hands it to the waiting pod
  before the old RS recreates its replacement (needed twice: the first delete let the old-RS
  replacement win the race). This deployment has churned 42 generations / 13 ReplicaSets — every
  grafana rollout that surges cross-node deadlocks this way; the pod-handoff delete is the
  standing fix.
- **Pre-existing findings (not S8 regressions)**:
  - Prometheus storage was **never applied**: valuesObject uses
    `prometheusSpec.storage.volumeClaimTemplate` but the chart key is `storageSpec` (documented
    identically in 80.x and 96.x) → silently dropped → prometheus runs on **emptyDir** (no
    persistence, 2y49d; its CR has no spec.storage). One-word fix, but it restarts prometheus and
    loses the current TSDB — user decision.
  - Thanos ruler is **dead config**: valuesObject sets `thanosRulerSpec` but never
    `thanosRuler.enabled: true` → ruler never deployed → **root cause of O5**. Enabling it adds a
    component + its own PVC — user decision.

---

## Phase 2 — Maintenance updates (behind; no open CRITICAL/HIGH at pinned version)

### M1 · Longhorn `[ ]`
- Pin: `core-service/templates/longhorn.yaml:19` → `1.7.2`; running **1.7.2** (manager/engine/UI)
- Target: **1.13.1** (latest chart). Go module is OSV-clean at 1.7.2, but it's a 2023 release shipping
  stale dependency binaries (qemu/SPDK CVEs Longhorn tracks per release: issues for 1.8.2, 1.11.x, 1.14.0).
- Caution: multi-version jump — plan a staged path (1.7 → … → 1.13), test in staging; backup target
  (Backblaze S3) and StorageClasses (longhorn-extras) need re-validation.

### M2 · Loki chart `[ ]`
- Pin: `core-service/templates/loki.yaml:20` → floating `14.*` (resolves to 14.2.1; Loki **3.7.2**, OSV-clean)
- Target: pin explicitly to **22.8.1** (Loki **3.7.11**). Floating wildcard = uncontrolled drift.
- Caution: chart 14 → 22 is a big jump — diff rendered manifests (deploymentMode/singleBinary values).

### M3 · k8s-monitoring (alloy) `[ ]`
- Pin: `core-service/templates/alloy.yaml:20` → `4.1.2`; running alloy **v1.16.1** (OSV-clean) +
  alloy-operator 1.8.1
- Target: **4.6.4**. Caution: your custom pipeline stages (log-level drops, journal reader) need a
  compat check against the new chart.

### M4 · external-dns `[ ]`
- Pin: `core-service/templates/external-dns.yaml:20,48` → `1.21.1` (both releases); running **0.21.0** (clean)
- Target: **1.24.0** (clean). Caution: the Hetzner webhook is a third-party image
  (`ghcr.io/mconfalonieri/external-dns-hetzner-webhook:v0.12.0`) — supply-chain review; also see M9.

### M5 · MetalLB `[ ]`
- Pin: `core-service/templates/metallb.yaml:18` → `0.16.1`; running **0.16.1** (clean)
- Target: **0.16.2** (clean). Trivial.

### M6 · Gatekeeper `[ ]`
- Pin: `core-service/templates/gatekeeper.yaml:19` → `v3.17.0`; running **v3.17.0** (clean)
- Target: **3.24.0** (clean). Note: this index lists versions without the `v` prefix; the `v`-prefixed
  revision resolves fine today (verified in cluster) — either form works.

### M7 · Actions Runner Controller `[ ]`
- Pin: `core-service/templates/arc-runners-controller.yaml` → chart `0.9.3`; running **0.9.3**
- Target: **0.15.1** (latest, Oct 2026). Chart-only bump (CRDs + controller).

### M8 · NetBird `[ ]`
- Pin: `core-charts/netbird-extras/values.yaml` → image tag `0.85.1`; running **0.85.1** (clean)
- Target: **0.86.1** (released 2026-12-28; OSV-clean). Caution: DaemonSet carries `SYS_ADMIN` —
  review whether it's still needed (see C8).

### M9 · cert-manager-webhook-hetzner `[ ]`
- Pin: `core-service/templates/cert-manager.yaml:38` → floating `0.*`; running **v0.10.0**
- Target: check latest and pin explicitly.

### M10 · maven-operator `[ ]`
- Pin: `core-service/templates/maven-operator.yaml` → floating range `>=0.3.0-0 <1.0.0-0` (ghcr.io/marchermans/charts)
- Target: pin to the current concrete version. (Own chart — coordinate with its release cadence.)

### M11 · Gateway API CRDs `[x]`
- Pin: `core-service/templates/gateway-api.yaml:25` → `v1.5.1` (experimental channel, CRDs only)
- Target: **v1.7.1** (latest, released 2026-12-18). CRDs only → low risk. Traefik depends on these.
- **Now required by S3**: traefik 3.8.3's experimental kubernetesgateway provider needs Gateway API
  CRDs ≥ v1.7.0 for its TCPRoute/TLSRoute/UDPRoute watches. The cluster's v1.5.1 is below that floor
  (its `tcproutes.gateway.networking.k8s.io` serves only `v1alpha2`) → the repeating traefik watch
  errors (O8). Bumping the pin to v1.7.1 clears them.
- **Done 2026-12-30** (1295fa8f78, pushed + verified). Pre-checks: CRD set additive (nothing removed;
  +3 files — xbackends/xtelemetrypolicies CRDs, vap_externalauthheaders VAP); gateways/gatewayclasses
  keep v1 served+storage in both versions. App reconciled Synced/Healthy (~4 min — large CRD replaces;
  no selfHeal needed, a targetRevision change is a normal git-driven sync). All 14 CRDs + 2 VAPs/bindings
  applied; tcproutes/tlsroutes/udproutes now serve v1 (were v1alpha2-only) → traefik O8 errors stopped
  (0 in last 3 min across all 3 pods, no restart); traefik Gateway still Programmed=True.

### M12 · Outside this repo (track separately) `[ ]`
- Rancher **2.11.3** (cattle-system) and RKE2 **v1.32.13** (kube-system) are not managed by
  core-service — track their advisories elsewhere.

---

## Phase 3 — Config-level hardening (not version bumps)

### C1 · ArgoCD exec surface `[ ]`
`exec.enabled: true` + RBAC grants `exec` on every app to your account and all three admin groups —
pod exec is a node-compromise path. Scope the `exec` rules or disable if unused.

### C2 · Traefik allowCrossNamespace `[ ]` (awareness)
`allowCrossNamespace: true` is needed for the nginx IngressRouteTCP bridge but widens the
cross-namespace surface several 2026 Traefik GHSAs target (fixed by the S3 bump). Keep, but be aware.

### C3 · Traefik dashboard `[ ]` (awareness)
Dashboard `insecure: true` on the internal entrypoint (port 9000) — port-forward only; never expose.

### C4 · Grafana log level `[ ]`
`log.level: debug` can leak secrets into logs — drop to `info`.

### C5 · Grafana simple-json plugin `[ ]`
`grafana-simple-json-datasource` is deprecated/unmaintained — consider removing.

### C6 · Strimzi watchAnyNamespace `[ ]`
`watchAnyNamespace: true` broadens operator RBAC — directly relevant to CVE-2026-55225 (S6).
Review whether all-namespace watching is still needed.

### C7 · Alloy privileged initContainer `[ ]`
Privileged pod on every node just to raise `fs.inotify.max_user_instances` — consider node-level
sysctl tuning instead.

### C8 · NetBird SYS_ADMIN `[ ]`
DaemonSet adds `NET_ADMIN` + `SYS_ADMIN`; `SYS_ADMIN` is very broad — review necessity.

### C9 · Third-party webhook image `[ ]`
`ghcr.io/mconfalonieri/external-dns-hetzner-webhook` — verify it's maintained and pin by digest
if possible.

### Fine as-is (verified, no action)
- ArgoCD `server.insecure: true` — TLS terminated at the ingress; standard pattern
- ArgoCD `admin.enabled: false` — good
- OAuth client IDs plaintext / client secrets sealed — good
- Loki `auth_enabled: false` — internal cluster only
- Sealed-secrets backup CronJob — fine
- cert-manager `dns01RecursiveNameservers` 8.8.8.8/1.1.1.1 — fine

---

## Phase 4 — Operational flags (from live cluster, 2026-12-30)

### O1 · sealed-secrets app health Unknown `[x]` — fixed by S1a (51ff7f7, verified Synced/Healthy)
### O2 · prometheus app OutOfSync + Degraded `[x]` — resolved 2026-12-31 (during S8)
Root cause: grafana rollout deadlock on the RWO data PVC (surge pod on a different node →
Multi-Attach → permanent Init hang), triggered by the be78c42 push re-syncing the app (its
extras git source = Andromeda HEAD). Fixed with the pod-handoff delete (see S8). App
Synced/Healthy on 96.13.1. Note: the prometheus app re-syncs on **every** Andromeda push.
### O3 · ldtteam, donator-auth, donator-auth-ha, parchment-versioning OutOfSync `[ ]`
  Leaf apps from external repos (LSAT etc.) — outside this repo; investigate in those repos.
  **donator-auth-ha resolved 2026-12-31**: its permanent OutOfSync root-caused to Strimzi 1.4.0
  CR-field stripping (operator rewrites the CR spec; app has no selfHeal → never auto-resynced)
  plus PVC label-propagation pruning (see S6/O9). Fixed via chart v0.5.310 + PVC annotations; app
  Synced/Healthy. Remaining: ldtteam, donator-auth, parchment-versioning (still open, external).
### O4 · hermans-code-fileshare health Unknown `[ ]` — investigate
### O5 · Thanos ruler configured but no running pod found `[ ]` — root-caused 2026-12-31
`thanosRuler.enabled` is never set in the app valuesObject (only `thanosRulerSpec` storage) →
the ruler was never deployed. Enabling = new component + its own PVC — user decision (S8 findings).
### O6 · CNPG operator restarts (384 in 219d) — API-server lease timeouts `[ ]`
`postgres-operator` pods exit(1) on "leader election lost" when lease Put/Get to the API server
times out (5 s). Infra-side (API-server/etcd latency), self-healing, unrelated to S5. Consider
tuning lease timings or API-server health; watch the restart cadence.
### O7 · patreon-tls certificate Ready=False `[ ]`
`chiselsandbits-patreon-redirector/patreon-tls`: "Issuing certificate as Secret does not exist"
— the Certificate targets a Secret that was never created. Pre-existing (66d); belongs to the
chiselsandbits repo, not core-service. Investigate there.
### O8 · traefik TCPRoute/gateway watch errors — Gateway API version gap `[x]` — fixed by M11
All 3 traefik 3.8.3 pods log every ~1–2 s: `Cannot list or watch *v1.TCPRoute … install the Gateway
API CRDs v1.7.0 or later (get tcproutes.gateway.networking.k8s.io)`. Cluster Gateway API is v1.5.1,
below traefik 3.8.3's floor. Non-fatal noise (no gateway-group TCPRoute/UDPRoute/TLSRoute objects;
Gateway Programmed; public plane answers; traefik.io routing fine). Resolved by M11 (Gateway API CRDs
→ v1.7.1). Surfaced by the S3 bump's stricter Gateway-API requirement.
  **DONE 2026-12-30** via M11 (1295fa8): route CRDs now serve v1 → traefik "Cannot list or watch
  *v1.TCPRoute" errors at 0 in the last 3 min (was every ~1–2 s); no traefik restart needed.

### O9 · Strimzi PVCs pruned by ArgoCD revision syncs (label propagation) `[x]` — fixed 2026-12-31
Operator copies the CR's ArgoCD-injected `instance` label onto PVCs (and re-applies it every
reconcile) → PVCs join the app tree but aren't in the desired manifest → pruned on every revision
sync (wiped auth-comms broker storage 2026-12-30T23:50:31Z, interrupting the 4.2.0→4.3.2 roll).
Fixed with per-PVC `Prune=false` + `IgnoreExtraneous` annotations (details + caveat in S6):
re-annotate any PVCs created by a future broker roll.

---

## Suggested order

S1a → S1b → S5 (small, clean) → S7 → S2 → S3 → S6 → S8 → S4 (dedicated session, last in
Phase 1 — biggest change, control plane, test in staging first) →
Phase 2 (M1–M12, one at a time) → Phase 3 (config, alongside the S-bumps) → O-flags as discovered.

## Method & sources

- Pins: `core-service/templates/*.yaml`, `core-charts/*/values.yaml` (this repo)
- Latest versions: upstream helm `index.yaml` per repo (fetched 2026-12-30); arc via GitHub packages
- Running versions: `kubectl get pods -A` images (cluster `andromeda`, 2026-12-30)
- Vulnerabilities: OSV API (`api.osv.dev/v1/query`), GitHub advisories API, strimzi.io/security
- `v`-prefixed `targetRevision`s (gatekeeper, traefik, sealed-secrets, cert-manager) all resolve —
  verified against the live cluster, not assumed
