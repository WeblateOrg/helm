## 1.1.2

[BUGFIX] Fix the `PodDisruptionBudget` when `podLabels` are set

## 1.1.0

[FEATURE] Add `extraEnv` and `extraEnvFrom` for environment variables from existing Secrets and ConfigMaps

## 1.0.0

### Breaking changes

- Bundled Redis cache was replaced with Valkey.
- Cache client and server configurations are now separate, check
  the new `cache.*` and `valkey.*` settings and adjust your existing values file accordingly.
- Default database index for cache server changed from 1 to 0, override `cache.db` with 1 to keep old default.
- Dedicated plaintext cache-password values were removed; use Kubernetes secrets for the supported authentication configuration.

## 0.5.39

[FEATURE] Disable Service account token auto-mounting

## 0.5.30

Bump a chart version

## 0.5.29

[FEATURE] Add support for `gatewayApi` and `httpRoute`, `tlsRoute` [#804](https://github.com/WeblateOrg/helm/pull/804)

## 0.5.28

[FEATURE] Add support for `topologySpreadConstraints` [#747](https://github.com/WeblateOrg/helm/pull/771)

[FEATURE] Add support for `PodDisruptionBudget` [#727](https://github.com/WeblateOrg/helm/pull/727)

## 0.5.27

[FEATURE] Add support for additional K8S resources [#731](https://github.com/WeblateOrg/helm/pull/731)

## 0.5.26

[FEATURE] Configurable service.publishNotReadyAddresses [#674](https://github.com/WeblateOrg/helm/pull/674)

## 0.5.25

[FEATURE] Add revisionHistoryLimit [#619](https://github.com/WeblateOrg/helm/pull/619)

[BUGFIX] Use bitnami images from docker.io/bitnamilegacy for dependencies due to bitnami deprecating their public catalog. See bitnami/charts#35164

## 0.5.24

[FEATURE] Add `timeoutSeconds` and `successThreshold` for **livenessProbe** and **readinessProbe** [#583](https://github.com/WeblateOrg/helm/issues/583)

## 0.5.23

[BUGFIX] Only trigger a reload of the pod, if the pod template change or the configuration changes [#557](https://github.com/WeblateOrg/helm/pull/557)

## 0.5.22

[FEATURE] Add podLabels [#554](https://github.com/WeblateOrg/helm/pull/554)
[BUGFIX] Remove unnecessary newlines in rendered chart [#556](https://github.com/WeblateOrg/helm/pull/556)

## 0.5.20

[BUGFIX] Remove `common.tplvalues.render` function [#502](https://github.com/WeblateOrg/helm/issues/502)

## 0.5.18

[BUGFIX] Change value `emailSSL` to `false` [#143](https://github.com/WeblateOrg/helm/issues/143)

## 0.5.16

[BUGFIX] Fix service name for Redis and Postgres [#327](https://github.com/WeblateOrg/helm/issues/327)
