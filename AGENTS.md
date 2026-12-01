# Agent instructions

GitOps repo for Backstage's workloads on the shared `bnjns` EKS cluster, managed by Argo CD. See
[README.md](README.md) for layout and workflow.

## YAML style

- Use single quotes for string values, not double quotes.

```yaml
# good
value: 'Europe/London'
newTag: '4.0.17'

# bad
value: "Europe/London"
newTag: "4.0.17"
```

## App structure

- Every `Application` lives in the `backstage-argocd` namespace and uses `project: backstage`.
- Enable automated sync with `prune: true` and `selfHeal: true`.
- Always set `ServerSideApply=true`. Never set `CreateNamespace=true` or commit `Namespace` manifests: the
  namespaces are created by the cluster owner.

- **Helm apps**: define the chart in the Argo CD `Application` (chart repo, chart name, `targetRevision`); put
  configuration in `<group>/<app>/values.yaml`, referenced via `$values`.

```yaml
# apps/<group>/<app>.yaml (example)
sources:
  - repoURL: <chart-repo-url>
    chart: <chart-name>
    targetRevision: <version>
    helm:
      valueFiles:
        - $values/<group>/<app>/values.yaml
  - repoURL: https://github.com/backstage-technical-services/eks-k8s.git
    targetRevision: HEAD
    ref: values
```

- **Non-Helm apps**: use Kustomize. Manifests live under `<group>/<app>/` with a `kustomization.yaml`; the Argo CD
  `Application` points at that path.

```yaml
# apps/<group>/<app>.yaml (example)
source:
  repoURL: https://github.com/backstage-technical-services/eks-k8s.git
  targetRevision: HEAD
  path: <group>/<app>
```

- Pin container image versions in `kustomization.yaml` under `images.newTag`. In workload manifests, use `:unknown` as
  the tag so manifests applied without Kustomize fail instead of pulling `:latest`.

```yaml
# <group>/<app>/deployment.yaml (example)
image: ghcr.io/example/app:unknown

# <group>/<app>/kustomization.yaml (example)
images:
  - name: ghcr.io/example/app
    newTag: '1.2.3'
```

- Give every manifest an explicit `metadata.namespace` (`backstage` or `backstage-tailscale`).

Scaffolding a new app end-to-end: use the `add-app` skill.

## Labels

Set the labels all of an app's objects share, including `bnjns.uk/owner: 'backstage'`, through Kustomize `labels:`
instead of copying them into each manifest. Never set `includeSelectors` or `includeTemplates`: selectors on
StatefulSets and Deployments are immutable. Write labels out only where they're needed: selectors, pod template
labels in the workload manifest, and labels that only some of the app's objects carry.

```yaml
# <group>/<app>/kustomization.yaml
labels:
  - pairs:
      app.kubernetes.io/name: '<app>'
      backstage.uk/component: '<app>'
      bnjns.uk/owner: 'backstage'
```

Helm apps and files rendered outside Kustomize set the labels in the manifest or chart values.

## Storage

Persistent data lives on the `backstage-data` EFS filesystem (`fs-05929b3d75352ac77`), one access point per volume.
Volumes are static: a `PersistentVolume` per access point, bound by a `PersistentVolumeClaim` that selects it by label.

- `storageClassName: aws-efs`, `ReadWriteMany`, `persistentVolumeReclaimPolicy: Retain`.
- `volumeHandle: 'fs-05929b3d75352ac77::<access-point-id>'` with `encryptInTransit: 'true'`.
- Label the PV and select it from the PVC with `backstage.uk/storage-name: <name>` plus the app's selector labels.
- Annotate every `PersistentVolume` with `argocd.argoproj.io/sync-options: 'Delete=false,Prune=false'`.
- Access points are created outside this repo; ask for the ID rather than inventing one.

CloudNativePG clusters are the exception: set `storage.storageClass: aws-efs-backstage-postgres` on the `Cluster`, and
its volumes are provisioned dynamically on `backstage-data`. Each gets its own access point, running as uid/gid `26`
(CloudNativePG's `postgres` user), in a `backstage/<pvc-name>` directory that is kept when the volume is deleted.

## Exposure

- **Tailscale**: annotate a `Service` to expose it on the tailnet through the operator in `backstage-tailscale`.

```yaml
metadata:
  annotations:
    tailscale.com/expose: 'true'
    tailscale.com/proxy-class: 'backstage'
```

- **Public**: the cluster's Traefik is internet-facing, so every `Ingress` is public. Reuse the Middlewares in the
  `backstage` namespace (`backstage-<name>@kubernetescrd`):

| Middleware | Purpose |
| --- | --- |
| `redirect-http-to-https` | Permanent redirect to HTTPS |
| `rate-limit` | 50 req/s average, burst 1000 |
| `ip-allowlist-internal` | Cluster service CIDR only |
| `ip-allowlist-trusted` | Fixed trusted ranges plus GitHub Actions IPv4 ranges |

`ip-allowlist-trusted` is not managed by Argo CD. A CronJob in `platform/traefik-middlewares` rebuilds it daily from
`update-ip-allowlist-trusted/fixed-ranges.txt` and `https://api.github.com/meta`; edit the fixed ranges there.

## Validation

Validate changes before committing:

- **Kustomize apps**: `kubectl kustomize <group>/<app>`
- **Helm apps**: `helm template <release> <chart> --repo <repo-url> --version <targetRevision> -f <group>/<app>/values.yaml`

## Security

- Never commit cleartext secrets. They live in OpenBao's `backstage` namespace, in the `secret/` KV mount at
  `<Kubernetes namespace>/<app>` (environment under it where there is one, e.g. `backstage/website-v4/prod`), with
  UPPER_SNAKE_CASE keys. Reference them with an `ExternalSecret` against the `openbao` `SecretStore` in the same
  namespace:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: <app>
  namespace: backstage
spec:
  secretStoreRef:
    kind: SecretStore
    name: openbao
  data:
    - secretKey: <KEY>
      remoteRef:
        key: backstage/<app>
        property: <KEY>
```

- Each `openbao` `SecretStore` only reads its own namespace's paths. Only `backstage` and `backstage-tailscale` have
  one; ask before adding an `ExternalSecret` in any other namespace.
- Never invent paths or keys; ask for the OpenBao path and keys if they are not already known.
