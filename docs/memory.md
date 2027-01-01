# Memory budgeting and scheduling conventions

This node (`quanianitis`) is a single-node k3s host with 16 GiB RAM and no
headroom. These notes record the measured footprint, the memory/QoS rules the
manifests must keep, and the conventions for adding VPS worker nodes.

## QoS rule (do not regress)

Application workloads stay **BestEffort** (no requests/limits) where possible;
do not add requests just to satisfy an audit. Do **not** make them Guaranteed by
setting `requests.memory == limits.memory`.

- **Elasticsearch** is the deliberate low-request Burstable exception:
  `requests.memory: 256Mi` with `limits.memory: 1024Mi` and a 512 MiB heap. The
  low request keeps its QoS Burstable so kubelet evicts it first when the node
  runs out of memory. Raising the request "to be safe" changes eviction order
  and is a regression.
- A memory request is for scheduling and eviction ranking, not a reservation of
  the working set. Keep requests below actual steady-state usage for
  evict-first workloads; keep limits as a runaway guard.
- Application workloads (Plane statefulsets, httpbin, grafana,
  kubernetes-dashboard, etc.) are intentionally left BestEffort with no
  requests/limits.
- Cilium/Longhorn/cert-manager/argocd/external-secrets/etc. are infrastructure;
  they carry Burstable requests (`request < limit`) so the scheduler and VPS
  workers have a realistic placement floor.

Known exceptions without memory requests, created outside the manifests and
unable to carry requests through chart values today:

- Longhorn's dynamically created `csi-*` Deployments, `longhorn-csi-plugin`
  DaemonSet, `engine-image-ei-*` DaemonSet, and `instance-manager-*` pods. The
  chart exposes no resource values for these; the static Longhorn
  manager/UI/driver-deployer workloads are patched in `infra/kustomize/longhorn`.
- k3s-managed `local-path-provisioner` and `metrics-server` in `kube-system`.

## Footprint baseline (container working set, MiB, 2027-01-01)

Pre-optimization measurement from kps Prometheus:

| Namespace | Total | Top consumers |
|---|---:|---|
| monitoring | 3370 | elasticsearch 1278, prometheus-kps 903, legacy prometheus-server 557, grafana 242, alloy 179, kps-kube-state-metrics 121, otel-operator 58, legacy prometheus-ksm 36 |
| plane | 1575 | plane-worker 720, beat 160, api 158, minio 145, space 140, rabbitmq 135, live 134 |
| rook-ceph | 1273 | mon 407, osd 391, mgr 247, rgw 212 *(ignored this round)* |
| longhorn-system | 950 | longhorn-manager 405, instance-manager 348, CSI sidecars 12 pods ~160 |
| argocd | 844 | application-controller 714 |
| kube-system | 487 | cert-manager-cainjector 155, csi-nfs 125, ksm 42, jobset 31 |
| n8n | 404 | n8n 388 |
| cilium-system | 362 | cilium-agent 248, operator 61 |
| gateway | 178 | envoy 82, envoy-gateway 61 |
| external-secrets | 139 | 3 controllers |
| reflector | 107 | 1 pod (OOM looping) |
| others | ~230 | firefly 110, duitku 39, httpbin 38, 1password 31, quanianitis-site 6 |

Node at the time of the audit: ~14.9 GiB used, **~0.9 GiB available**, swap
2.35 / 2.37 GiB used; k3s restarted under the pressure.

After removing the legacy Prometheus stack and duplicate KSM, pinning Plane's
Celery worker to 2 children, shrinking Elasticsearch to a 512m heap, scaling
Longhorn CSI sidecars to 1, and fixing reflector's limit: node available is
**~2.8 GiB**, swap **~1.1 GiB used**, 85 running pods.

Target budget per namespace going forward (working set):

| Namespace | Target |
|---|---:|
| monitoring | ≤ 2.3 GiB (prometheus-kps ~0.9, elasticsearch ~0.95, grafana/alloy/otel the rest) |
| plane | ≤ 1.1 GiB |
| longhorn-system | ≤ 0.9 GiB (manager ~0.35, instance-manager ~0.35, rest CSI) |
| argocd | ≤ 0.9 GiB (application-controller ~0.8) |
| kube-system | ≤ 0.45 GiB |
| cilium-system | ≤ 0.35 GiB |
| n8n | ≤ 0.4 GiB |
| rook-ceph | unchanged / ignored |

Anything that pushes node available below ~2 GiB or causes swap to fill again
should be treated as a regression.

## Scheduling conventions for VPS worker nodes

- **Storage-bound workloads** (anything with a Longhorn or local-path PVC,
  including Plane's statefulsets, Elasticsearch, Rook Ceph) are pinned by PV
  node affinity automatically. Do not add hard `nodeSelector`s for them; the
  volume's node affinity is the real placement constraint.
- **Stateless workloads** (Plane app deployments, n8n, firefly, gateway,
  dashboards, etc.) stay unpinned and movable. Their memory requests are what
  lets the scheduler place them on VPS workers later, so keep requests an
  honest low estimate rather than 0.
- **Node role label convention**:
  - core node `quanianitis`: `homelab.io/role=core`
  - online VPS workers: `homelab.io/role=worker`
  - Prefer soft affinity (`preferredDuringSchedulingIgnoredDuringExecution`)
    over hard selectors so pods can still land on the core node during an
    outage; reserve hard selectors for genuinely node-local services.
- **Kubelet reservation settings**: the core node's `kubelet.yaml` currently
  has no `systemReserved`, `kubeReserved`, or `evictionHard` thresholds.
  Configure those on every VPS node *before* scheduling application pods there:
  `kubeReserved.memory` (sized to the node's pods/kubelet overhead),
  `systemReserved.memory`, and `evictionHard.memory.available` should all be
  set so an overcommitted worker evicts pods rather than losing kubelet/k3s.
