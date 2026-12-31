# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update Envoy Gateway to [v1.10.1](https://gateway.envoyproxy.io/news/releases/notes/v1.10.1), which fixes ten upstream security advisories. `DynamicResolver` backends can no longer reach loopback and link-local addresses, and the rate limit service now requires the client certificate issued by Envoy Gateway.
- Update the rate limit image to `a7a61514`.

## [1.11.0] - 2026-12-02

### Changed

- Update Envoy Gateway to [v1.10.0](https://gateway.envoyproxy.io/news/releases/notes/v1.10.0). See the upstream release notes for breaking changes.
- Update Envoy Proxy image to `distroless-v1.40.2`.
- Expose upstream support for extra init and sidecar containers on the controller.
- Prepare for generated CI: the values schema is generated from annotated values and kept out of the upstream sync, and free-form upstream objects stay open.

### Removed

- Remove Kong from the performance tests and the `perf-report` skill. The `keyauth` suite now runs against Envoy Gateway only.

### Fixed

- Allow the API server to reach the topology injector webhook, which timed out and delayed scheduling of every proxy pod by 10s.

## [1.10.5] - 2026-11-03

### Changed

- Update Envoy Gateway to [v1.9.3](https://gateway.envoyproxy.io/news/releases/notes/v1.9.3).
- Update Envoy Proxy image to `distroless-v1.39.6`, which includes CVE fixes and ca-certificates without the compromised eMudhra intermediate CAs.
- Update architect to v10.16.4, which pushes the chart to the git catalogs with the architect GitHub App instead of the `catalogbot` account.

### Fixed

- Fix the basic e2e suite for `gateway-api-bundle` v2, which deploys `envoy-gateway` as a Flux `HelmRelease` instead of an `App` CR.
- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [1.10.4] - 2026-09-29

### Added

- Chart metadata: add `io.giantswarm.application.managed` annotation (`"true"`).

### Changed

- Fix all performance tests suites.
- Fix stale and contradictory instructions in `CLAUDE.md` and the `perf-report` claude skill.
- Update Envoy Gateway to [v1.9.2](https://gateway.envoyproxy.io/news/releases/notes/v1.9.2).

## [1.10.3] - 2026-09-01

### Changed

- Bump performance test dependencies: `ingress-nginx` to 4.3.5 and `kong-app` to 5.2.3 and remove `Release` setting from config.
- Update Envoy Gateway to [v1.9.1](https://gateway.envoyproxy.io/news/releases/notes/v1.9.1).

## [1.10.2] - 2026-08-31

### Removed

- Remove the `karpenter.sh/do-not-disrupt` annotation from the Envoy Gateway control-plane pods.

## [1.10.1] - 2026-08-20

### Fixed

- Point the `eg.image` fallback at the `gsoci.azurecr.io` mirror. When both `global.images.envoyGateway.image` and `deployment.envoyGateway.image.repository` are empty, the chart resolved the Envoy Gateway control plane, certgen and `shutdownManager` images to `docker.io/envoyproxy/gateway:<chart version>` — a tag that never exists upstream, ignoring `global.imageRegistry`.
- Honour `global.imageRegistry` and `global.imagePullSecrets` in the CRD installer Job, so the `envoy-gateway-crds` image can be pulled from a private mirror like every other image in the chart.

## [1.10.0] - 2026-08-19

### Changed

- **Breaking:** Use upstream's `global.imageRegistry` value instead of `global.image.registry`, dropping the image registry patch now that upstream supports the override natively.
- Update Envoy Gateway to [v1.9.0](https://gateway.envoyproxy.io/news/releases/notes/v1.9.0). Requires Gateway API v1.6 CRDs. Note that Lua `EnvoyExtensionPolicy` is now opt-in via `config.envoyGateway.extensionApis.enableLua`, and `EndpointSliceIndex` is enabled by default and can raise control plane memory usage.
- Pin `gateway-api-crds` to 1.9.0 in the e2e and performance test suites.
- Update `perf-report` claude skill:
  - the report is posted as a tar file in the PR's comments.
  - `perf-report` no longer needs a `cluster_id`.
  - fix the nginx `downstream_rps`, `cpu_usage` and `memory_usage` queries: they
    filtered on the `kube-system` namespace, but the performance suites install
    `ingress-nginx` into `default`, so those three metrics were always empty and
    the comparison table rendered them as `—`.
  - in pipeline mode the skill no longer publishes: the `generate-perf-report`
    Tekton task creates the branch, uploads the tarball, verifies it and posts the
    comment itself, and the agent writes its interpretation to `narrative.md`
    instead. `gh` moved from the CI allowlist's allow list to its deny list.
  - retry Mimir requests in `fetch_metrics.py`, so a report survives the stalls
    of a `kubectl port-forward` to the management cluster.
  - add `.claude/perf-report-ci-settings.json`, the permission allowlist used by
    the pipeline's `generate-perf-report` task (`--permission-mode dontAsk`).
  - stop using a `$DIR` shell variable in the `SKILL.md` examples and spell the
    script paths out literally. A permission rule cannot match past a variable
    assignment, so the `DIR=... && python3 "$DIR/fetch_metrics.py" ...` form the
    examples produced was denied under the CI allowlist even though
    `Bash(python3 *)` is allowed — the agent could not run a single script and
    the pipeline reported success with no report.

### Added

- Add control plane startup, liveness and readiness probes as configurable values.

## [1.9.0] - 2026-07-28

### Changed

- Update Envoy Gateway to [v1.8.3](https://gateway.envoyproxy.io/news/releases/notes/v1.8.3).
- Update cert-manager config in the cluster values for all performance test suites.

### Added

- Set `karpenter.sh/do-not-disrupt: "true"` on the Envoy Gateway control-plane pods, so Karpenter does not voluntarily consolidate them. A control-plane reschedule forces the Envoy proxies to reconnect and can leave them wedged with stale/absent TLS secrets over delta xDS until restarted (see [envoyproxy/gateway#9519](https://github.com/envoyproxy/gateway/issues/9519)).
- Add `perf-report` repo-specific claude skill to automatically generate performance test report as html files.

## [1.8.0] - 2026-07-14

### Added

- Add `basicauth` performance test suite.
- Add `keyauth` performance test suite.
- Add `mobilelatency` performance test suite.

### Changed

- Set `giantswarm-critical` priorityClass on the Envoy Gateway control plane pods.
- Add `circuitBreaker` config field in bundle values for envoy performance test suites to better sustain high request load.
- Configure Envoy Gateway to be HA by default.
- Move apps' versions in dependencies_test files from each performance test suite into a single file used in each of those.
- Update Envoy Gateway to [v1.8.2](https://gateway.envoyproxy.io/news/releases/notes/v1.8.2) (data plane Envoy bumped to v1.38.3).

### Fixed

- Fix kong performance tests in `basic` and `basicauth` suites.

## [1.7.3] - 2026-06-09

### Added

- Import load testing framework from microservices-demo app.

### Fixed

- Correct the ports path and format in the Envoy Gateway ingress `CiliumNetworkPolicy`. The previous empty `toPorts` entry put the endpoint into default-deny mode, silently dropping all xDS connections from new proxy pods.

## [1.7.2] - 2026-06-08

### Changed

- Update Envoy Gateway to [v1.8.1](https://gateway.envoyproxy.io/news/releases/notes/v1.8.1) (data plane Envoy bumped to v1.38.1).

## [1.7.1] - 2026-05-28

### Changed

- Envoy Gateway CRDs are no longer installed as Helm-managed resources. Instead, a dedicated Docker image (`gsoci.azurecr.io/giantswarm/envoy-gateway-crds`) is built and a pre-install/pre-upgrade hook Job applies the CRDs via `kubectl apply --server-side`. This avoids CRD ownership conflicts and allows safe upgrades.

## [1.7.0] - 2026-05-22

### Changed

- Update Envoy Gateway to [v1.8.0](https://gateway.envoyproxy.io/news/releases/notes/v1.8.0).

## [1.6.2] - 2026-05-07

### Changed

- Update Envoy Gateway to [v1.7.2](https://gateway.envoyproxy.io/news/releases/notes/v1.7.2).
- Grant infra-manager `get/list/watch` on Secrets when `GatewayNamespace` deploy mode is used with explicit watch namespaces.

## [1.6.1] - 2026-04-01

### Changed

- Update Envoy Gateway to [v1.7.1](https://gateway.envoyproxy.io/news/releases/notes/v1.7.1).

## [1.6.0] - 2026-02-23

### Changed

- Update Envoy Gateway to [v1.7.0](https://gateway.envoyproxy.io/news/releases/notes/v1.7.0).

## [1.5.0] - 2026-02-10

### Added

- Add convenience values switch for enabling [Envoy Gateway Backend extension](https://gateway.envoyproxy.io/docs/tasks/traffic/backend/). Disabled by default.
- Add optional Kyverno policies for restricting usage of Backend resources with problematic targets like localhost, cloud metadata endpoints, envoy admin ports or dynamic resolver usage.
  See `values.yaml` file for more information.

### Changed

- Update Envoy Gateway to [v1.6.3](https://gateway.envoyproxy.io/news/releases/notes/v1.6.3).

## [1.4.1] - 2026-01-19

### Changed

- Add values switch to allow egress traffic to outside world of envoy-gateway control plane pods. This is required in certain cases where SecurityPolicies need to obtain additional configuration from OIDC or JWT providers.

## [1.4.0] - 2026-01-12

### Changed

- Update Envoy Gateway to [v1.6.1](https://gateway.envoyproxy.io/news/releases/notes/v1.6.1).
- Update Chart.yaml to use updated `io.giantswarm.application.team` annotation

## [1.3.0] - 2026-01-09

### Added

- Add PodLogs resource for log collection

### Changed

- Update Envoy Gateway to [v1.5.6](https://gateway.envoyproxy.io/news/releases/notes/v1.5.6).

## [1.2.0] - 2025-11-11

### Changed

- Apply CRDs as templates with the keep annotation.

## [1.1.0] - 2025-11-05

### Changed

- Update Envoy Gateway to [v1.5.4](https://gateway.envoyproxy.io/news/releases/notes/v1.5.4).

## [1.0.0] - 2025-10-29

### Changed

- Update Envoy Gateway to [v1.4.4](https://gateway.envoyproxy.io/news/releases/notes/v1.4.4).
- Sync with upstream Helm chart.
- Refactor Image patch, now using the `globa.image.registry` value.

### Removed

- Drop PSS patch as now the chart is compliant.

## [0.3.0] - 2025-03-05

### Added

- Add PodMonitor scraping envoy-gateway controller.

## [0.2.0] - 2025-02-05

### Changed

- Upgrade envoy-gateway to [v1.3.0](https://github.com/envoyproxy/gateway/releases/tag/v1.3.0).

### Removed

- Remove namespace from values
- Remove the bundled Gateway API CRD file. We're installing these separately as part of the [gateway-api-bundle](https://github.com/giantswarm/gateway-api-bundle)

## [0.1.0] - 2024-12-19

- changed: `app.giantswarm.io` label group was changed to `application.giantswarm.io`
- Sync with upstream 1.2.1 helm chart
- Add team cabbage annotation and label
- Add values.schema.json
- Adapt the namespace to our taste
- Set requests and limits for certgen Job
- Improve security for PSS compliance

[Unreleased]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.11.0...HEAD
[1.11.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.5...v1.11.0
[1.10.5]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.4...v1.10.5
[1.10.4]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.3...v1.10.4
[1.10.3]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.2...v1.10.3
[1.10.2]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.7.3...v1.8.0
[1.7.3]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.6.2...v1.7.0
[1.6.2]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/envoy-gateway-app/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/envoy-gateway-app/releases/tag/v0.1.0
