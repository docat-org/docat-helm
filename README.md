# docat helm

[![CI](https://github.com/docat-org/docat-helm/actions/workflows/ci.yaml/badge.svg)](https://github.com/docat-org/docat-helm/actions/workflows/ci.yaml)
[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/docat)](https://artifacthub.io/packages/search?repo=docat)

![](https://raw.githubusercontent.com/docat-org/.github/main/logo.png)

## Install chart

```bash
helm repo add docat https://docat-org.github.io/docat-helm
helm repo update
helm upgrade --install docat docat/docat
```

Or from a clone of this repository:

```bash
helm upgrade --install docat ./charts/docat
```

See the [chart README](charts/docat/README.md) for persistence, exposing Docat, all values
and [upgrading from 0.x](charts/docat/README.md#upgrading-from-0x).

## CI

Every pull request, push to `main` and a weekly schedule run [`.github/workflows/ci.yaml`](.github/workflows/ci.yaml):

1. `helm lint` and [kubeconform](https://github.com/yannh/kubeconform) validation of the rendered manifests.
2. Install the chart on a [k3s](https://k3s.io) cluster (via [k3d](https://k3d.io)) with the chart `appVersion`
   and the `latest` Docat image, then run `helm test` and [`ci/smoke-test.sh`](ci/smoke-test.sh), which uploads docs
   through the API, reads them back and checks they survive a pod restart and a `helm uninstall` and install.
3. Install chart `0.0.1`, upload docs, upgrade to the current chart following
   [Upgrading from 0.x](charts/docat/README.md#upgrading-from-0x) and check the docs are still there.

A specific Docat image tag can be tested by running the workflow manually (`workflow_dispatch`).

The smoke test also runs against any cluster where the chart is installed:

```bash
helm upgrade --install docat ./charts/docat --wait
./ci/smoke-test.sh
```

## Releasing

Bump `version` in [`charts/docat/Chart.yaml`](charts/docat/Chart.yaml) (and `appVersion` for a new Docat image) and
replace the `artifacthub.io/changes` annotation with the changes of the new version. When merged to `main`,
[`.github/workflows/release.yaml`](.github/workflows/release.yaml) creates the GitHub Release and updates the Helm
repository on the `gh-pages` branch, which [Artifact Hub](https://artifacthub.io) indexes.

New Docat releases are picked up by [`.github/workflows/update-docat.yaml`](.github/workflows/update-docat.yaml),
which runs weekly (or manually) and opens a pull request that updates `appVersion`, the chart `version` and the
Artifact Hub annotations, then runs the CI on it. Merging that pull request releases the chart.
[Dependabot](.github/dependabot.yml) keeps the GitHub Actions up to date.

## License

[MIT](LICENSE)
