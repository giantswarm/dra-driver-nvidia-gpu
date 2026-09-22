# Release Process

This is the Giant Swarm fork of `kubernetes-sigs/dra-driver-nvidia-gpu`. It does **not** use
upstream's release automation — that workflow was removed, because chart publishing here runs
through CircleCI and the `architect` orb instead.

## Versioning

The chart version is deliberately **decoupled** from `appVersion`:

- `appVersion` tracks upstream exactly (e.g. `0.5.0`).
- `version` continues the Giant Swarm line (e.g. `26.0.0`), because the chart is already
  published in the catalog at `25.3.2-flatcar.1` and semver would sort upstream's `0.x`
  *below* it, so clusters would never be offered the upgrade.

Bump `version` in `helm/dra-driver-nvidia-gpu/Chart.yaml` following semver against the previous
**chart** version, not upstream's.

## Cutting a release

1. Make sure the image referenced by the chart exists in the Giant Swarm mirror. The chart's
   default tag is `v<appVersion>`, and retagger keeps
   `gsoci.azurecr.io/giantswarm/dra-driver-nvidia-gpu` in sync with
   `registry.k8s.io/dra-driver-nvidia/dra-driver-nvidia-gpu` via
   `images/skopeo-registry-k8s-io.yaml` in `giantswarm/retagger`. Verify with
   `crane ls gsoci.azurecr.io/giantswarm/dra-driver-nvidia-gpu` before tagging — a missing tag
   means every pod lands in `ImagePullBackOff`.
2. Move the `CHANGELOG.md` entries from `## [Unreleased]` into a new version section.
3. Tag the merge commit on `main` with the chart version, prefixed with `v`:

   ```sh
   git tag -s v26.0.0 -m "v26.0.0"
   git push origin v26.0.0
   ```

4. CircleCI's `package-and-push-chart-on-tag` workflow packages the chart and pushes it to
   `giantswarm-catalog`. `.abs/main.yaml` sets `replace-chart-version-with-git: true`, so the
   **tag** determines the published chart version — it must match `Chart.yaml`. The catalog job
   also sets `override_app_version: false` so `appVersion` (and therefore the image tag)
   survives the build.

## Known deviations from upstream

- `kubeletPlugin.networkPolicy.enabled` and `controller.networkPolicy.enabled` default to
  `true`. Giant Swarm clusters run a `default-deny-all` NetworkPolicy in `kube-system`; without
  these the kubelet plugin cannot reach the API server and silently publishes no `ResourceSlice`.
- The chart lives at `helm/dra-driver-nvidia-gpu/` rather than `deployments/helm/`.
- Requires NVIDIA driver 570 or newer. See the upgrade notes in `CHANGELOG.md`.
