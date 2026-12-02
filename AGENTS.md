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

- **Apps named for their environment** (objects such as `prod-<app>` and `staging-<app>`): use a base that holds every
  object in full, and an overlay per environment, even when there's only one, that only modifies it. An object that is
  almost entirely different per environment, such as an Ingress, is written out in full in each overlay instead, in a
  file of its own. Each overlay has its own `Application`, `apps/<group>/<env>-<app>.yaml`, named `<env>-<app>`.
- The base is a Kustomize `Component` (`apiVersion: kustomize.config.k8s.io/v1alpha1`), and each overlay includes it
  under `components:`. A kustomization's `labels:` only reach the objects it builds, but a component's also reach the
  objects the overlay adds itself.

```text
<group>/<app>/base/             kind: Component; every shared object; 'unknown' where each environment sets its value
<group>/<app>/overlays/<env>/   kustomization.yaml, patches.yaml and the environment's own objects, such as ingress.yaml
```

- In each overlay, `namePrefix: '<env>-'` names the objects. It renames PersistentVolumes too, and the `backstage`
  AppProject only allows `backstage-*`, so an inline `PrefixSuffixTransformer` under `transformers:` adds `backstage-`
  to their names afterwards. `namePrefix` doesn't reach the Secrets ExternalSecrets create, so a `replacements` entry
  copies the ExternalSecret's name into the workloads' `secretRef`. Values that contain the environment, such as
  OpenBao paths and EFS subpaths, have `${env}` in its place in the base, and a `replacements` entry writes the
  overlay's `backstage.uk/environment` label into them. The add-app skill has a complete overlay.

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

Apps with overlays set the labels every environment shares in the base component's `labels:`, and
`app.kubernetes.io/name: '<env>-<app>'` and `backstage.uk/environment: '<env>'` in each overlay's `labels:`. Patch the
environment label into selectors and pod templates.

Helm apps and files rendered outside Kustomize set the labels in the manifest or chart values.

## Storage

Persistent data lives on the `backstage-data` EFS filesystem (`fs-05929b3d75352ac77`). Volumes are static: a
`PersistentVolume` per access point or subpath, bound by a `PersistentVolumeClaim` that selects it by label.

- `storageClassName: aws-efs`, `ReadWriteMany`, `persistentVolumeReclaimPolicy: Retain`.
- `volumeHandle: 'fs-05929b3d75352ac77::<access-point-id>'` for an access point, or
  `'fs-05929b3d75352ac77:/<path>'` for a subpath, with `encryptInTransit: 'true'`.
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

- **Public**: the cluster's Traefik is internet-facing, so every `Ingress` is public. Redirect HTTP to HTTPS with the
  cluster's `redirect-http-to-https` Middleware in the `default` namespace
  (`default-redirect-http-to-https@kubernetescrd`, or `namespace: default` from an `IngressRoute`). Reuse the
  Middlewares in the `backstage` namespace (`backstage-<name>@kubernetescrd`) for the rest:

| Middleware | Purpose |
| --- | --- |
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
