# Docat

Helm chart for [Docat](https://github.com/docat-org/docat), a simple server to host versioned documentation.

## Install

```bash
helm repo add docat https://docat-org.github.io/docat-helm
helm repo update
helm upgrade --install docat docat/docat
```

Upload docs as a zip archive with [docatl](https://github.com/docat-org/docatl) or the API:

```bash
curl -X POST -F "file=@docs.zip" http://<docat-host>/api/<project>/<version>
```

## Persistence

Docat stores its docs and database on a single `ReadWriteOnce` volume mounted at `/var/docat`,
so the chart runs one replica with the `Recreate` strategy.

The volume survives pod restarts and, by default, `helm uninstall` too (`persistence.keep`).
Installing again with the same release name reuses it. To delete the docs after uninstalling,
delete the PersistentVolumeClaim:

```bash
kubectl delete pvc docat
```

## Exposing Docat

Anyone who can reach the API can upload docs to new or unclaimed projects, so consider protecting it at the Ingress,
e.g. with an authentication middleware or a separate Ingress for uploads. Docat limits uploads to `100M` by default:
raise it with the `MAX_UPLOAD_SIZE` environment variable and, if needed, the body size limit of your Ingress controller.

```yaml
env:
  - name: MAX_UPLOAD_SIZE
    value: 500M
ingress:
  enabled: true
  className: nginx
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: 500m
  hosts:
    - host: docs.example.com
      paths:
        - path: /
          pathType: Prefix
```

## Values

| Key | Default | Description |
|---|---|---|
| `image.repository` | `ghcr.io/docat-org/docat` | Docat image |
| `image.tag` | `""` | Image tag, defaults to the chart `appVersion` |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `env` | `[]` | Extra environment variables, e.g. `MAX_UPLOAD_SIZE` (default `100M` in the image) |
| `envFrom` | `[]` | Extra environment variables from ConfigMaps or Secrets |
| `service.type` | `ClusterIP` | Service type |
| `service.port` | `80` | Service port (the container always listens on `80`) |
| `ingress.enabled` | `false` | Create an Ingress |
| `ingress.className` | `""` | IngressClass name |
| `ingress.annotations` | `{}` | Ingress annotations, e.g. auth middleware or max body size |
| `ingress.hosts` | `chart-example.local` | Ingress hosts and paths |
| `ingress.tls` | `[]` | Ingress TLS |
| `persistence.enabled` | `true` | Store docs in a PersistentVolumeClaim; when `false` they are lost on restart |
| `persistence.existingClaim` | `""` | Use an existing PersistentVolumeClaim instead of creating one |
| `persistence.keep` | `true` | Keep the PersistentVolumeClaim on `helm uninstall`; installing again with the same release name reuses it |
| `persistence.storageClass` | `""` | StorageClass; empty uses the cluster default, `-` disables dynamic provisioning |
| `persistence.accessModes` | `[ReadWriteOnce]` | Volume access modes |
| `persistence.size` | `8Gi` | Volume size |
| `persistence.annotations` | `{}` | PersistentVolumeClaim annotations |
| `livenessProbe` / `readinessProbe` | HTTP `GET /` | Container probes |
| `resources` | `{}` | Container resources |
| `podAnnotations` | `{}` | Pod annotations |
| `podSecurityContext` / `securityContext` | `{}` | Pod and container security contexts |
| `serviceAccount.create` | `true` | Create a ServiceAccount |
| `nodeSelector` / `tolerations` / `affinity` | empty | Pod scheduling |

## Upgrading from 0.x

Chart `1.0.0` replaces the `StatefulSet` with a `Deployment` and removes the `replicaCount` and `autoscaling` values
(the HPA never worked, as it targeted a `Deployment`).

The `StatefulSet` volume is not deleted by the upgrade, so reuse it with `persistence.existingClaim`.
Its name is `<fullname>-<fullname>-0`, which is `docat-docat-0` for a release named `docat`:

```bash
kubectl get pvc   # find the existing claim
helm upgrade docat docat/docat --set persistence.existingClaim=docat-docat-0
```

This upgrade path is tested in CI.

## Source and issues

[github.com/docat-org/docat-helm](https://github.com/docat-org/docat-helm)
