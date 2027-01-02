# quanianitis-site

The origin for `staging.quanianitis.com`: a static blog export stored in the
homelab's Ceph (Rook) object store and served by nginx.

This document is the maintenance manual. The goal is that someone who has never
seen this chart can deploy, roll back, rotate a credential, or debug a 502
without reading the commit history.

For a diagram-first walkthrough of the whole setup (request path, CI pipeline,
pointer chain, pod internals, storage, secrets, failure modes, production
boundary), open [`docs/architecture/index.html`](../../../docs/architecture/index.html)
in a browser — one self-contained HTML file with inline SVG diagrams.

## 1. What is running where

```
  reader
    │  HTTPS
    ▼
  Cloudflare (proxied)  ──► Cloudflare Access app `staging_quanianitis_com`
    │                       (only evaluates proxied hostnames; 302 → login)
    ▼
  VPS 47.250.55.24:443  ──► frps ──► frpc ──► Envoy Gateway `public`
    │                                           listener `site-staging`
    │                                           (TLS: Let's Encrypt
    │                                            staging-quanianitis-com-tls)
    ▼
  HTTPRoute quanianitis-site  (namespace quanianitis-site)
    ▼
  Service quanianitis-site:80 ──► Deployment/quanianitis-site
                                    │
                                    ├─ initContainer `mirror-release`
                                    │    rclone copy s3:<bucket>/<prefix> → /srv/site
                                    │    (emptyDir, read once at pod start)
                                    └─ container `nginx`
                                         nginx-unprivileged :8080, serves /srv/site
```

Publishing path (CI, from the blog repo `ianqchan/quanianitis.com`):

```
  blog push (data/** or public/**) or workflow_dispatch
    │
    ├─ 1. build static export            (next build, EXPORT=1)
    ├─ 2. rclone copy ./out             → s3:quanianitis-site/releases/<git-sha>/
    ├─ 3. rclone check --one-way        (refuse a partial prefix)
    ├─ 4. commit prefix=releases/<sha>  → homelab repo, infra/charts/quanianitis-site/release.conf
    └─ 5. prune releases older than 90d (best effort, never the live one)
              │
              ▼
  ArgoCD application `quanianitis.in-cluster.services.quanianitis-site`
  (auto-sync, prune, selfHeal) → new ConfigMap name → new pod → mirror → ready → old pod gone
```

Bucket access has two faces, same credential:

- **Write, from CI:** `https://storage.api.quanianitis.com/quanianitis-site/...`
  through Gateway listener `api-https`. The HTTPRoute `site-storage`
  (`infra/kustomize/rook-ceph-cluster/publish-route.yaml`) only routes paths
  under `/quanianitis-site`, so the S3 admin API and other buckets are
  unreachable. TLS is the wildcard `*.api.quanianitis.com` cert.
- **Read, in-cluster:** `http://rook-ceph-rgw-site.rook-ceph.svc:80`, plain
  HTTP, pod network only.

There is no database, no PVC, no image build, and no backup. The bucket is
derived from the blog git repo, and the served tree is derived from the bucket.
Everything here can be rebuilt from git.

## 2. Repository map

| Path | What it is |
| --- | --- |
| `infra/charts/quanianitis-site/release.conf` | **The deployment pointer.** `prefix=` is the live release. `endpoint=` and `bucket=` rarely change. |
| `infra/charts/quanianitis-site/kustomization.yaml` | Renders the two ConfigMaps (content-hashed) and the resources below. |
| `infra/charts/quanianitis-site/deployment.yaml` | init container (mirror) + nginx container, probes, security contexts, emptyDir. |
| `infra/charts/quanianitis-site/nginx/default.conf` | nginx server block: routing, cache headers, gzip, redirects, 404, dotfile deny. |
| `infra/charts/quanianitis-site/nginx/security-headers.conf` | CSP + hardening headers, included by every location that sets its own header. |
| `infra/charts/quanianitis-site/httproute.yaml` | Attaches hostname `staging.quanianitis.com` to Gateway listener `site-staging`. |
| `infra/charts/quanianitis-site/service.yaml` | ClusterIP :80 → pod :8080. |
| `deployments/applications/services/quanianitis-site.yaml` | ArgoCD Application (child of app-of-apps `quanianitis.in-cluster.services`). |
| `infra/kustomize/gateway/gateway.yaml` | Listener `site-staging` (hostname, cert secret, allowedRoutes). |
| `infra/kustomize/gateway/certificate-site.yaml` | cert-manager Certificate for `staging.quanianitis.com`. |
| `infra/kustomize/gateway/securitypolicy-site.yaml` | Listener-scoped no-auth policy overriding the gateway-wide Dex OIDC policy. |
| `infra/kustomize/rook-ceph-cluster/values-cluster.yaml` | Ceph cluster + `cephObjectStores` (`site`) + `cephObjectStoreUsers` (publisher, uploader) + the bucket bring-up procedure comment. |
| `infra/kustomize/rook-ceph-cluster/publish-route.yaml` | Public S3 endpoint for CI: HTTPRoute `site-storage`, no-auth policy, 10m request timeout. |

The blog-side half lives in `ianqchan/quanianitis.com`:
`.github/workflows/upload.yaml` (deploy) and `.github/workflows/rollback-staging.yaml`
(rollback). Both talk to this chart only by editing `release.conf`.

## 3. Day-to-day operations

### 3.1 How a deployment actually happens

`prefix=` in `release.conf` is rendered by `configMapGenerator` into a ConfigMap
whose **name includes a content hash** (`quanianitis-site-s3-<hash>`). Editing
the pointer changes the ConfigMap name, which changes the pod template, which
makes ArgoCD roll a new ReplicaSet:

1. New pod starts; init container `mirror-release` lists the prefix. If it is
   empty or missing it exits non-zero — **fail closed**. The new pod never
   becomes Ready and the old pod keeps serving.
2. `rclone copy` mirrors the prefix into `/srv/site` (emptyDir).
3. Readiness probe `GET /healthz` passes; the Service switches over.
4. Old pod terminates (`maxUnavailable: 0`, `maxSurge: 1`).

A static (non-hashed) ConfigMap name would break all of this: ArgoCD would
update the data in place and no pod would ever notice. Do not "simplify" the
configMapGenerator into a plain ConfigMap.

### 3.2 Deploy

Automatic: push to the blog repo touching `data/**` or `public/**`.
Manual (including for a re-run of the current HEAD): GitHub → Actions →
**quanianitis.com upload blog** → Run workflow on `main`.

To confirm what is live:

```sh
cd /path/to/homelab
grep '^prefix=' infra/charts/quanianitis-site/release.conf

kubectl -n argocd get application quanianitis.in-cluster.services.quanianitis-site
kubectl -n quanianitis-site get deploy,pods
curl -sI --resolve staging.quanianitis.com:443:47.250.55.24 https://staging.quanianitis.com/
```

After pushing a change to this chart (nginx config, deployment, etc.), ArgoCD
picks it up on its next poll (or force it):

```sh
kubectl -n argocd patch application quanianitis.in-cluster.services.quanianitis-site \
  --type merge -p '{"metadata":{"annotations":{"argocd.argoproj.io/refresh":"hard"}}}'
kubectl -n quanianitis-site rollout status deploy/quanianitis-site --timeout=180s
```

### 3.3 Rollback

Because every release is an immutable `releases/<sha>/` prefix, rollback is a
pointer change — no rebuild, no upload:

- From CI: Actions → **quanianitis.com rollback staging** → Run workflow with
  the blog commit sha to serve. It verifies the prefix has objects, then commits
  the pointer.
- By hand (fastest, e.g. while Actions is down): edit `prefix=` in
  `release.conf` back to the previous sha, commit, push. ArgoCD does the rest in
  under a minute.
- The previous value is always in `git log -p infra/charts/quanianitis-site/release.conf`
  or in the deploy commit messages (`deploy: staging.quanianitis.com -> releases/<sha>`).

### 3.4 Changing nginx behaviour

Edit `nginx/default.conf` or `nginx/security-headers.conf` in this chart,
commit, push. `quanianitis-site-nginx` is also content-hashed, so the change
rolls the pod. Nothing is baked into an image; there is no build step.

Two nginx facts that have already bitten this config:

- `add_header` is **not inherited** into a location that declares its own
  `add_header`. Every location here that sets `Cache-Control` re-includes
  `security-headers.conf`. If you add a location with `add_header`, include the
  snippet too.
- `rewrite ... permanent` (and any 301) builds an **absolute** `Location`
  from nginx's own listen port (`:8080`) and scheme (`http`) unless
  `absolute_redirect off;` is set. It is set at the top of the server block
  for this reason; keep it.

### 3.5 The bucket (Rook/Ceph)

The bucket `quanianitis-site` and all release prefixes live in the `site`
CephObjectStore. Bucket *creation* and *ownership* are one-time out-of-band
steps documented in `infra/kustomize/rook-ceph-cluster/values-cluster.yaml`
(`cephObjectStores` comment block) — Ceph 20 has no `bucket create` CLI.

List releases / inspect with a throwaway pod (recipe in the same comment block;
`--command` is required because the rclone image entrypoint is `rclone`):

```sh
kubectl -n rook-ceph run rgw-once --rm -i --restart=Never \
  --image=docker.io/rclone/rclone:1.67.0 --command -- /bin/sh -c '...'
# see values-cluster.yaml around `cephObjectStores` for the full command
```

Cluster health / bucket stats (note the realm flags — the toolbox defaults to
realm `default`, which this store does not use, and looks empty):

```sh
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s
kubectl -n rook-ceph exec deploy/rook-ceph-tools -- \
  radosgw-admin --rgw-realm=site --rgw-zonegroup=site --rgw-zone=site bucket stats
```

## 4. Credentials

There are three secrets in play. None of them is in git.

### 4.1 `site-publisher` — the only key handed out

- Created by Rook: CephObjectStoreUser `site-publisher` in `values-cluster.yaml`.
- Lives in cluster as Secret `rook-ceph/rook-ceph-object-user-site-site-publisher`
  (keys `AccessKey`, `SecretKey`, `Endpoint`). Rook-generated, cap-less, owns
  the bucket.
- Mirrored into `quanianitis-site` by **emberstack/reflector** under the same
  name (the Deployment references that name). Reflector only mirrors a source
  that has opted in, and Rook offers no way to put annotations on the Secret it
  generates, so the opt-in is a one-time command:

  ```sh
  kubectl -n rook-ceph annotate secret \
    rook-ceph-object-user-site-site-publisher --overwrite \
    reflector.v1.k8s.emberstack.com/reflection-allowed=true \
    reflector.v1.k8s.emberstack.com/reflection-allowed-namespaces=quanianitis-site \
    reflector.v1.k8s.emberstack.com/reflection-auto-enabled=true \
    reflector.v1.k8s.emberstack.com/reflection-auto-namespaces=quanianitis-site
  ```

- Consumed by:
  - the mirror init container, from the mirrored Secret in `quanianitis-site`;
  - GitHub Actions, from the **`staging` environment secrets** in the
    `ianqchan/quanianitis.com` repo:
    `HOMELAB_S3_ENDPOINT` (`https://storage.api.quanianitis.com`),
    `HOMELAB_S3_ACCESS_KEY`, `HOMELAB_S3_SECRET_KEY`.

**When Rook regenerates the Secret** (the CephObjectStoreUser is deleted and
re-created, or `spec.keys` is set) the annotations die with it. Symptoms: the
mirror Secret in `quanianitis-site` goes stale (or the init container throws
`CreateContainerConfigError`), and CI starts getting 403 `SignatureDoesNotMatch`.
Fix: re-run the `annotate` command and update the two GitHub secrets with the
same procedure as below.

**Rotation** (do both consumers together; there is a short window):

```sh
# 1. Cluster side — delete the Rook-managed secret; Rook recreates it on reconcile.
kubectl -n rook-ceph delete secret rook-ceph-object-user-site-site-publisher
# 2. Re-apply the reflector annotations (they are gone with the Secret).
kubectl -n rook-ceph annotate secret rook-ceph-object-user-site-site-publisher --overwrite ...  # as above
# 3. Push the new key to GitHub (values piped, never echoed).
kubectl -n rook-ceph get secret rook-ceph-object-user-site-site-publisher -o jsonpath='{.data.AccessKey}' | base64 -d \
  | gh secret set HOMELAB_S3_ACCESS_KEY -R ianqchan/quanianitis.com -e staging
kubectl -n rook-ceph get secret rook-ceph-object-user-site-site-publisher -o jsonpath='{.data.SecretKey}' | base64 -d \
  | gh secret set HOMELAB_S3_SECRET_KEY -R ianqchan/quanianitis.com -e staging
# 4. Roll the site pod so the mirror picks up the new key.
kubectl -n quanianitis-site rollout restart deploy/quanianitis-site
```

(If the access key itself stays the same and only the secret changes, step 4 is
still required: the init container read the old value at pod start.)

### 4.2 `HOMELAB_REPO_TOKEN` — GitHub Actions → homelab repo

The `deploy-staging` job clones `ian-cq/homelab` and pushes the pointer commit,
using the `staging` environment secret `HOMELAB_REPO_TOKEN`.

Currently this is the maintainer's own `gh` OAuth token (`gh auth token`), which
has `repo` scope — broader than this job needs. **Preferred future state:** a
fine-grained PAT scoped to `ian-cq/homelab` only, permission *Contents: Read and
write*, stored in the same GitHub secret. When a `gh auth refresh` rotates the
token, update this secret in the same session:

```sh
gh auth token | gh secret set HOMELAB_REPO_TOKEN -R ianqchan/quanianitis.com -e staging
```

### 4.3 `site-uploader` — admin key, stays in `rook-ceph`

CephObjectStoreUser with `user: "*"` / `bucket: "*"` caps. It is for
`radosgw-admin` work in the toolbox and manual recovery only. It is **not**
mirrored and **not** in CI. Do not hand it out.

### 4.4 Cloudflare / TLS (outside this chart)

- DNS: `staging` A record → `47.250.55.24`, proxied, in
  `personal-infra/cloudflare/quanianitis/quanianitis.com/a.yaml`. **Proxied is
  required** — the `staging_quanianitis_com` Access app only applies to proxied
  hostnames. DNS-only silently makes the preview public.
- Access app + policy: `personal-infra/cloudflare/base/access.tf` (leave as is).
- Origin certificate: cert-manager `Certificate staging-quanianitis-com` with
  `letsencrypt-prod` (DNS-01 via Cloudflare). Renews automatically;
  `renewBefore: 360h`, ECDSA, `rotationPolicy: Always`. Rotated certs are
  picked up by Envoy from the Secret; no action needed.
- Zone SSL mode must stay Full or Full (strict) — the origin only listens on
  443 and the tunnel's port 80 is a redirect to https.

## 5. Capacity, retention, and failure modes

- **Capacity:** one 3 GiB OSD (`ceph-osd` LV) backs the whole Ceph cluster. One
  release is ~15.5 MiB / ~140 objects. That is roughly a hundred releases worth
  of room, plenty at blog cadence.
- **Retention:** `upload.yaml` prunes `releases/` older than 90 days after each
  deploy (`rclone delete --min-age 90d --rmdirs --exclude "/<live sha>/**"`).
  It is `continue-on-error` on purpose: failing to prune must not fail a
  publish. It is also why a blog left untouched for four months does not lose
  its own live release — the exclude protects the current sha.
- **When the OSD fills:** new uploads fail with 507/NoSpace, the mirror guard
  may fail for a new pointer, and the *running* pod keeps serving its in-memory
  tree. Recover by pruning old releases with the rclone pod recipe (delete all
  but the current `prefix=`), then decide whether the store needs more disk —
  options are noted in the `values-cluster.yaml` header comment.
- **Ceph `HEALTH_WARN`:** this is a single-node, single-OSD, replica-1 cluster
  (`osd_pool_default_size: 1`). Warnings like `MON_DISK_LOW`, `1/1 OSDs
  available`, `POOL_NO_REDUNDANCY`, `OSD_SCRUB_ERRORS` after restarts are the
  expected steady state, not an incident. `ceph -s` showing `HEALTH_OK` is
  possible but not the baseline. Only `HEALTH_ERR`, OSD down, or RGW pod down
  matter for the blog.
- **Data loss is survivable:** the bucket content is reproducible from the blog
  git repo (`workflow_dispatch` rebuilds and re-uploads). The cluster is not
  backed up and does not need to be.

## 6. Troubleshooting

| Symptom | First look | Likely cause / fix |
| --- | --- | --- |
| `staging.quanianitis.com` returns Cloudflare 302 to login | expected when not authenticated | Access app; nothing to fix |
| 502 / 503 from Cloudflare or Envoy | `kubectl -n quanianitis-site get pods`, `kubectl -n quanianitis-site get httproute` | pod not Ready (init failed), or Gateway listener/cert issue |
| New deploy never rolls / ArgoCD `ComparisonError` | `kubectl -n argocd get application quanianitis.in-cluster.services.quanianitis-site` | `release.conf` must be committed (it must not match `*.env`, which is gitignored); pointer points to a prefix that is missing/empty |
| Rollout stuck `0/1`, init container logs `release prefix ... is empty or missing` | `kubectl -n quanianitis-site logs deploy/quanianitis-site -c mirror-release` | wrong `prefix=` value, upload never completed, or old release was pruned. Old pod is still serving; fix pointer or re-upload |
| Init container `CreateContainerConfigError` | `kubectl -n quanianitis-site describe pod ...` | mirror Secret missing — Rook recreated the source Secret and the reflector annotations were lost. Re-annotate (§4.1) |
| CI upload returns 403 `SignatureDoesNotMatch` / `AccessDenied` | GitHub Actions log of "Upload release prefix" | secret mismatch with the current Rook key (§4.1 rotation), or `site-publisher` no longer owns the bucket (`radosgw-admin bucket chown --bucket=quanianitis-site --uid=site-publisher`) |
| CI fails "Flip the release pointer" | Actions log | `HOMELAB_REPO_TOKEN` expired/rotated — update §4.2; the release prefix is already uploaded, re-run the job or flip the pointer by hand |
| `rclone` in CI can't reach endpoint | `curl -sI https://storage.api.quanianitis.com/quanianitis-site/` should give 403 XML | endpoint DNS/route down: check listener `api-https`, HTTPRoute `site-storage` in rook-ceph |
| `/feed.xml` or `/tags/<tag>/feed.xml` 404 | local `out/` after build | RSS script writes to `out/` (and `public/`); if empty, the build step regressed |
| `/blog/` returns 301 to a wrong host | `nginx/default.conf` | `absolute_redirect off;` must be present |
| Stale content after a successful deploy | `grep '^prefix=' release.conf` vs the sha you expected; `kubectl -n quanianitis-site get cm` | pointer commit did not land, ArgoCD did not sync, or the new pod is still mirroring (check init logs) |
| Truncated/404 assets after a deploy | `rclone check` in CI should have failed | re-run the workflow for that commit; inspect the prefix object count |

Useful commands:

```sh
# what is the app doing
kubectl -n argocd get application quanianitis.in-cluster.services.quanianitis-site \
  -o jsonpath='{.status.sync.status} {.status.sync.revision} {.status.health.status}{"\n"}'

# what the pod is serving from
kubectl -n quanianitis-site get deploy quanianitis-site -o jsonpath='{range .spec.template.spec.initContainers[0].env[*]}{.name}={.value}{"\n"}{end}'
kubectl -n quanianitis-site get cm
kubectl -n quanianitis-site logs deploy/quanianitis-site -c mirror-release --tail=50
kubectl -n quanianitis-site logs deploy/quanianitis-site -c nginx --tail=50

# probe the origin directly (bypasses Cloudflare/Access)
curl -sI --resolve staging.quanianitis.com:443:47.250.55.24 https://staging.quanianitis.com/
curl -sI --resolve staging.quanianitis.com:443:47.250.55.24 https://staging.quanianitis.com/healthz

# cert + gateway
kubectl -n gateway get certificate staging-quanianitis-com
kubectl -n gateway get gateway public
```

## 7. Upgrades and drift guards

- **nginx image:** pinned in `deployment.yaml`
  (`nginxinc/nginx-unprivileged:1.27.4-alpine`). Bump the tag, commit, push,
  watch the rollout; re-check `/`, a 404, and a `/blog/` redirect afterwards.
- **rclone:** pinned twice and they must stay equal —
  `docker.io/rclone/rclone:1.67.0` in `deployment.yaml` (init container) and
  the download URL in both `.github/workflows/upload.yaml` and
  `.github/workflows/rollback-staging.yaml`. Bump both in the same change;
  flags verified on one version should not be assumed on another.
- **Ceph / Rook:** the versions live in
  `infra/kustomize/rook-ceph-cluster/values-cluster.yaml` (`cephVersion.image`)
  and `infra/kustomize/rook-ceph/`. Treat a Ceph upgrade as a planned change:
  drain expectations are noted in the values comments, and Rook is single-node.
  After any upgrade, re-verify the bucket still lists (`radosgw-admin ...
  bucket stats`) and that `storage.api.quanianitis.com/quanianitis-site/` still
  answers 403 (not 404/502).
- **Ceph config:** `osd_memory_target` is at the 896 MiB floor Ceph 20 accepts;
  anything lower fails config and stalls reconcile. Don't lower it.
- **Gateway / cert-manager / Envoy:** shared with other hostnames. A change to
  `infra/kustomize/gateway/` affects all of them; verify
  `staging.quanianitis.com`, `auth.quanianitis.com`, `firefly.api.*`,
  `storage.api.*` after any gateway change.
- **Cloudflare:** DNS for `staging` and the Access app are in
  `personal-infra`. Keep `staging` proxied; keep TLS mode Full (strict).

## 8. Disaster recovery

| Loss | Recovery |
| --- | --- |
| Site pod / emptyDir | Automatic: pod restarts, init container re-mirrors the current `prefix=`. |
| The `quanianitis-site` bucket (Ceph reset, OSD replaced) | The object store itself comes back from `values-cluster.yaml`; then redo the one-time bucket bring-up (create via rclone `mkdir`, `bucket chown --uid=site-publisher`, re-annotate the reflector Secret), then re-run the blog workflow (`workflow_dispatch`) — it re-uploads `releases/<sha>/` and commits the pointer. |
| The whole node / cluster | Rebuild the cluster from this repo; same as above. Nothing is unique to the cluster except the Ceph data, which is itself derived from git. |
| Cloudflare Access or DNS misconfigured | `personal-infra` is the source of truth; `terraform plan/apply` in `cloudflare/`. |
| Cert not renewing | `kubectl -n gateway describe certificate staging-quanianitis-com`; check cert-manager logs and the Cloudflare API token secret `62a-quanianitis-com-cloudflare-api` in `cert-manager` namespace. |

## 9. Production (`quanianitis.com`) — not migrated, and the cutover runbook

Production is **deliberately still served by Google Cloud Storage** via the
`deploy-production` job in `upload.yaml` (browser upload on GitHub `release`
events, GCS bucket `quanianitis.com`). This chart only owns staging. Do not
change production DNS or the GCS job without a deliberate decision.

When a cutover is wanted, the shape it would take (each step is an independent
decision, none has been done):

1. **Public hostname listener.** Add a `site-production` listener to
   `infra/kustomize/gateway/gateway.yaml` for `quanianitis.com` (the apex — the
   existing wildcards do not cover it) with its own cert-manager Certificate
   and a listener-scoped no-auth SecurityPolicy, mirroring `site-staging`.
   `quanianitis.com` is Cloudflare-proxied today, so the zone's TLS mode
   (Full strict) still applies.
2. **A production route/app.** Either a second HTTPRoute on the same nginx
   Deployment (same content, different hostname) or a separate ArgoCD app with
   its own `release.conf` pointing at the same bucket. Same content is fine:
   production and staging currently publish the same export.
3. **Cloudflare:** change the apex `CNAME`/proxy target from GCS to the VPS
   (`personal-infra/cloudflare/quanianitis/quanianitis.com/`), removing the
   GCS-specific records only after the origin is verified with `curl --resolve`.
   Do not touch MX/DKIM/SPF/DMARC or `cloudflare/base/access.tf`.
4. **CI:** in `upload.yaml`, switch the `release` trigger from
   `deploy-production` (GCS) to the same upload+pointer steps as staging
   (separate pointer/prefix namespace, e.g. `releases/prod/<sha>` or a second
   bucket).
5. **Rollback:** same pointer-flip model; keep the GCS job available until
   production has served from the homelab for a while, so reverting DNS is a
   valid fallback.

## 10. Invariants worth not breaking

1. `release.conf` must stay committed and must not be renamed to `*.env`
   (`.gitignore` excludes `*.env`; an untracked pointer makes ArgoCD fail to
   render the chart).
2. Release prefixes are immutable. Never `rclone sync` over an existing
   `releases/<sha>/`, and never let the prune step lose the live sha.
3. `prefix` changes only through CI (or a deliberate hand edit in an incident).
4. ConfigMaps stay content-hashed (`configMapGenerator`); that is the rollout
   trigger.
5. Mirror init container stays fail-closed.
6. nginx keeps `absolute_redirect off`, `server_tokens off`, `gzip_proxied any`,
   `try_files $uri $uri/index.html $uri.html =404`, and the security headers
   snippet included in each location that sets headers.
7. Cloudflare `staging` stays proxied; TLS mode stays Full (strict).
8. `storage.api.quanianitis.com` only routes `/quanianitis-site` — don't widen
   the path match; that prefix plus the cap-less publisher key is the blast
   radius control.
9. rclone version in workflows equals the init container's image tag.
10. The admin `site-uploader` key never leaves the `rook-ceph` namespace.

## 11. Periodic maintenance checklist

| Cadence | Check |
| --- | --- |
| Every deploy (automatic) | CI green; ArgoCD Synced/Healthy; spot-check `/`, a post, and `/feed.xml` |
| Monthly | `kubectl -n rook-ceph exec deploy/rook-ceph-tools -- ceph -s` (HEALTH_ERR? OSD up?); `df`/`rclone size` on the bucket vs the 3 GiB OSD; `kubectl -n quanianitis-site get pods` (restarts?) |
| Quarterly | Confirm certificate renewed (`kubectl -n gateway get certificate`); confirm old releases pruned; `kubectl -n quanianitis-site get cm` shows only current hashes; review nginx image / rclone / Ceph versions for updates; `gh secret list -R ianqchan/quanianitis.com -e staging` still has all four |
| After any cluster rebuild or Rook change | Re-annotate the reflector Secret (§4.1); verify bucket ownership; verify CI endpoint answers 403 XML |
| After any `gh auth refresh` / token rotation | Update `HOMELAB_REPO_TOKEN` (§4.2) |
