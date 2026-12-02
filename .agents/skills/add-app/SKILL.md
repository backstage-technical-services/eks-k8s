---
name: add-app
description: >-
  Add a new Argo CD Application to Backstage's eks-k8s GitOps repo. Use when
  creating a new app, adding a service, or scaffolding Application manifests
  and app configuration under apps/ and the matching group directory.
---

# Add App

## Checklist

- [ ] Create `apps/<group>/<app>.yaml` (Argo CD `Application` in `backstage-argocd`, `project: backstage`)
- [ ] Create app payload under `<group>/<app>/`, as a base and an overlay per environment if its objects are named for
  their environment (see below)
- [ ] Choose a sync wave from dependency principles below (confirm against peers under `apps/`)
- [ ] Match existing `Application` defaults: automated sync with prune and selfHeal, `ServerSideApply=true`,
  no `CreateNamespace`
- [ ] Set shared labels, including `bnjns.uk/owner: 'backstage'`, through Kustomize `labels:` (no
  `includeSelectors`/`includeTemplates`)
- [ ] Give persistent data a static EFS volume (see Storage below)
- [ ] Validate with `kubectl kustomize` or `helm template` (see [AGENTS.md](../../../AGENTS.md))

## Groups and sync waves

Put the `Application` under `apps/<group>/` next to related apps. Payload lives at `<group>/<app>/`.

| Group | Put here when… |
| --- | --- |
| `platform` | Other apps depend on it (RBAC, operators, shared middlewares) |
| `databases` | It is a shared database server |
| `services` | It is a supporting service or workload |
| `sites` | It is one of Backstage's websites |

Sync waves are **dependency bands**, not a catalogue of current apps:

| Wave | Put here when… |
| --- | --- |
| `0` | It is RBAC |
| `10` | It is a platform service other apps rely on |
| `20` | It is a database |
| `30` | It is an ordinary workload that depends on the above |
| `40` | It is a site, which can depend on everything above |

When unsure, open a similar `Application` under `apps/<group>/` and match its `argocd.argoproj.io/sync-wave`. Prefer an
existing band over inventing a new number. High-level overview: [README.md](../../../README.md).

## Helm app

1. `Application` in `apps/<group>/<app>.yaml` with multi-source: chart + `$values` ref
2. Values in `<group>/<app>/values.yaml`
3. Pin chart version via `targetRevision` in the `Application`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <app>
  namespace: backstage-argocd
  annotations:
    argocd.argoproj.io/sync-wave: '<wave>'
spec:
  project: backstage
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
  destination:
    server: https://kubernetes.default.svc
    namespace: backstage
  # Only for kinds this app actually manages that have /spec/replicas.
  # Deployment → kind: Deployment; StatefulSet → kind: StatefulSet; skip for DaemonSet.
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - RespectIgnoreDifferences=true
      - ServerSideApply=true
```

Set the chart's common labels, if it has them, in `values.yaml`.

## Kustomize app

1. `Application` in `apps/<group>/<app>.yaml` pointing at `<group>/<app>`
2. Manifests + `kustomization.yaml` under `<group>/<app>/`, each with an explicit `metadata.namespace`
3. Pin image versions in `kustomization.yaml`; use `:unknown` in workload manifests

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <app>
  namespace: backstage-argocd
  annotations:
    argocd.argoproj.io/sync-wave: '<wave>'
spec:
  project: backstage
  source:
    repoURL: https://github.com/backstage-technical-services/eks-k8s.git
    targetRevision: HEAD
    path: <group>/<app>
  destination:
    server: https://kubernetes.default.svc
    namespace: backstage
  # Only for kinds this app actually manages that have /spec/replicas.
  # Deployment → kind: Deployment; StatefulSet → kind: StatefulSet; skip for DaemonSet.
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - RespectIgnoreDifferences=true
      - ServerSideApply=true
```

```yaml
# <group>/<app>/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

labels:
  - pairs:
      app.kubernetes.io/name: '<app>'
      backstage.uk/component: '<app>'
      bnjns.uk/owner: 'backstage'

resources:
  - service.yaml
  - deployment.yaml

images:
  - name: <image>
    newTag: '<version>'
```

Kustomize `labels:` only reaches object metadata, so don't repeat its labels in the manifests. Write the pod template
labels out in the workload, and keep the selector to a stable label such as `backstage.uk/component: <app>`.

## Apps named for their environment

When the app's objects carry their environment in their names (`prod-<app>`, `staging-<app>`), split the payload into a
base and an overlay per environment, even if there's only one environment. An object that is almost entirely different
per environment, such as an Ingress, goes in each overlay in full, in a file of its own. Each overlay gets its own
`Application`, `apps/<group>/<app>-<env>.yaml`, named `<app>-<env>` and pointing at `<group>/<app>/overlays/<env>`.

```text
<group>/<app>/
  base/
    kustomization.yaml     kind: Component; shared labels and resources
    <manifests>            every shared object in full
  overlays/<env>/
    kustomization.yaml     components, namePrefix, environment labels, patches, replacements, transformers, newTag
    patches.yaml           what differs: environment labels in selectors and pod templates, config values
    ingress.yaml           the environment's own objects, in full
```

The base holds every shared object, unprefixed. A value that each environment sets for itself is `unknown` in the base;
a value that only some environments change keeps its usual value. Where a value contains the environment, `${env}`
stands in for it, as in `backstage/<app>/${env}` or `fs-05929b3d75352ac77:/<app>/${env}/<volume>`.

The base is a Kustomize `Component`, so its `labels:` also reach the objects each overlay adds itself.

```yaml
# <group>/<app>/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

labels:
  - pairs:
      backstage.uk/component: '<app>'
      bnjns.uk/owner: 'backstage'

resources:
  - service.yaml
  - deployment.yaml
```

```yaml
# <group>/<app>/overlays/<env>/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namePrefix: '<env>-'

labels:
  - pairs:
      app.kubernetes.io/name: '<env>-<app>'
      backstage.uk/environment: '<env>'

components:
  - ../../base

resources:
  - ingress.yaml

patches:
  - path: patches.yaml
  - target:
      kind: PersistentVolumeClaim
    patch: |-
      - op: add
        path: /spec/selector/matchLabels/backstage.uk~1environment
        value: '<env>'

replacements:
  - source:
      kind: ExternalSecret
    targets:
      - select:
          kind: Deployment
        fieldPaths:
          - spec.template.spec.containers.*.envFrom.*.secretRef.name
  - source:
      kind: ExternalSecret
      fieldPath: metadata.labels.[backstage.uk/environment]
    targets:
      - select:
          kind: ExternalSecret
        fieldPaths:
          - spec.data.*.remoteRef.key
        options:
          delimiter: '/'
          index: 2
      - select:
          kind: PersistentVolume
        fieldPaths:
          - spec.csi.volumeHandle
        options:
          delimiter: '/'
          index: 2

transformers:
  - |-
    apiVersion: builtin
    kind: PrefixSuffixTransformer
    metadata:
      name: persistentvolume-names
    prefix: 'backstage-'
    fieldSpecs:
      - kind: PersistentVolume
        path: metadata/name

images:
  - name: <image>
    newTag: '<version>'
```

```yaml
# <group>/<app>/overlays/<env>/patches.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <app>
  namespace: backstage
spec:
  selector:
    matchLabels:
      backstage.uk/environment: <env>
  template:
    metadata:
      labels:
        app.kubernetes.io/name: <env>-<app>
        backstage.uk/environment: <env>
---
apiVersion: v1
kind: Service
metadata:
  name: <app>
  namespace: backstage
spec:
  selector:
    backstage.uk/environment: <env>
```

- Patches run before `namePrefix`, so they name objects by their base name, with `namespace` for namespaced objects.
- Objects an overlay writes itself, like `ingress.yaml`, use base names too (`<app>`), since `namePrefix` applies to
  them. Names it doesn't reach, such as an Ingress's TLS `secretName`, are written in full (`<env>-<app>-tls`).
- Kustomize `labels:` don't reach selectors or pod templates, so the environment label goes into them through patches.
  Without it in a Service's selector, one environment's Service sends traffic to the other's pods.
- `namePrefix` renames PersistentVolumes too, and the `backstage` AppProject only allows `backstage-*`; the
  `PrefixSuffixTransformer` runs after it and adds `backstage-` back.
- A replacement's `index` is the position of the `${env}` segment once the value is split on `delimiter`.

## Storage

Persistent data uses a static EFS volume: a `PersistentVolume` on an access point or a subpath of
`fs-05929b3d75352ac77`, and a `PersistentVolumeClaim` that selects it by label. Access points are created in Terraform;
ask for the ID. A subpath volume uses `volumeHandle: 'fs-05929b3d75352ac77:/<path>'` instead.

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: backstage-<app>
  labels:
    backstage.uk/storage-name: <app>
  annotations:
    argocd.argoproj.io/sync-options: 'Delete=false,Prune=false'
spec:
  accessModes:
    - ReadWriteMany
  volumeMode: Filesystem
  storageClassName: aws-efs
  persistentVolumeReclaimPolicy: Retain
  capacity:
    storage: <size>
  csi:
    driver: efs.csi.aws.com
    volumeHandle: 'fs-05929b3d75352ac77::<access-point-id>'
    volumeAttributes:
      encryptInTransit: 'true'
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <app>
  namespace: backstage
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: aws-efs
  resources:
    requests:
      storage: <size>
  selector:
    matchLabels:
      backstage.uk/component: <app>
      backstage.uk/storage-name: <app>
```

## Exposure

- **Tailscale only**: annotate the `Service` with `tailscale.com/expose: 'true'` and
  `tailscale.com/proxy-class: 'backstage'`.
- **Public**: every `Ingress` on the cluster is internet-facing. Only add one when the app has its own authentication,
  and attach the Middlewares it needs: the cluster's `default-redirect-http-to-https@kubernetescrd`, and a `backstage`
  IP allowlist where appropriate. See [AGENTS.md](../../../AGENTS.md#exposure).

## Secrets

If the app needs secrets, add an `ExternalSecret` (pattern in [AGENTS.md](../../../AGENTS.md#security)) as
`<group>/<app>/externalsecret.yaml`. The OpenBao entry must already exist at `<Kubernetes namespace>/<app>` — ask for
its path and keys rather than inventing them.

- **Kustomize apps**: list `externalsecret.yaml` in `kustomization.yaml` resources.
- **Helm apps**: let the `$values` source also render it, and label it in the manifest.

```yaml
    - repoURL: https://github.com/backstage-technical-services/eks-k8s.git
      targetRevision: HEAD
      ref: values
      path: <group>/<app>
      directory:
        include: 'externalsecret.yaml'
```
