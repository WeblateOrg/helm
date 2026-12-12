# weblate

![Version: 1.1.1](https://img.shields.io/badge/Version-1.1.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2026.12.2.0](https://img.shields.io/badge/AppVersion-2026.12.2.0-informational?style=flat-square)

Weblate is a free web-based translation management system.

**Homepage:** <https://weblate.org/>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| tarioch | <patrick@ch.tario.org> |  |
| nijel | <michal@weblate.org> |  |

## TL;DR;

```console
$ helm repo add weblate https://helm.weblate.org
$ helm install my-release weblate/weblate
```

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://charts.bitnami.com/bitnami | postgresql | 18.12.16 |
| https://valkey.io/valkey-helm/ | valkey | 0.12.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| adminEmail | string | `""` | Email of Admin Account |
| adminPassword | string | `""` | Password of Admin Account |
| adminUser | string | `""` | Name of Admin Account |
| affinity | object | `{}` |  |
| allowedHosts | string | `"*"` | Hosts that are allowed to connect |
| caCertSecretName | string | `""` | Secret containing a custom CA cert bundle to be mounted. See https://docs.weblate.org/en/latest/admin/install.html?highlight=certificates#using-custom-certificate-authority |
| caCertSubPath | string | `""` | Name of the CA cert bundle in the secret, e.g. ca-certificates.crt or ca-bundle.crt |
| cache.db | int | `0` | Logical database index on the cache server |
| cache.existingSecret.passwordKey | string | `""` | Key in the secret containing the password for the cache server |
| cache.existingSecret.secretName | string | `""` | Secret containing the password for the cache server |
| cache.host | string | `""` | Cache server hostname |
| cache.port | string | `"6379"` | Cache server port |
| cache.username | string | `""` | Cache server username |
| configOverride | string | `""` | Config override. See https://docs.weblate.org/en/latest/admin/install/docker.html#custom-configuration-files |
| containerSecurityContext.enabled | bool | `false` |  |
| debug | string | `"0"` | Enable debugging |
| defaultFromEmail | string | `""` | From email for outgoing emails |
| emailHost | string | `"chart-example.local"` | Host for sending emails |
| emailPassword | string | `""` | Password for sending emails |
| emailPort | int | `587` | Port for sending emails |
| emailSSL | bool | `false` | Use SSL when sending emails |
| emailTLS | bool | `true` | Use TLS when sending emails |
| emailUser | string | `""` | User name for sending emails |
| existingSecret | string | `""` | Name of existing secret, Make sure it contains the keys postgresql-user, postgresql-password, email-user, email-password, admin-user, admin-password Also note to set the existingSecret values for the Valkey and Postgresql subcharts |
| externalSecretName | string | `""` | An external secret, in the same namespace, that will be use to set additional (environment) configs. |
| extraConfig | object | `{}` | Additional (environment) configs. Values will be evaluated as templates. See https://docs.weblate.org/en/latest/admin/install/docker.html#docker-environment |
| extraEnv | list | `[]` | Additional environment variables for the Weblate container, as a list of Kubernetes `EnvVar`, for example to read a single key with `valueFrom.secretKeyRef` |
| extraEnvFrom | list | `[]` | Additional sources for the Weblate container's environment, as a list of Kubernetes `EnvFromSource`, such as `secretRef` or `configMapRef` |
| extraObjects | list | `[]` |  |
| extraSecretConfig | object | `{}` | Same as `extraConfig`, but created as secrets. Values will be evaluated as Helm templates |
| extraVolumeMounts | list | `[]` | Additional volume mounts to be added to the container. Values will be evaluated as templates. Normally used with `extraVolumes` |
| extraVolumes | list | `[]` | Additional volumes to be added to the deployment. Values will be evaluated as templates. Requires setting `extraVolumeMounts` |
| fullnameOverride | string | `""` |  |
| gatewayApi.enabled | bool | `false` | Enable Gateway API resources (Gateway and HTTPRoute) |
| gatewayApi.gateway.addresses | list | `[]` | Gateway addresses for requesting specific IPs or hostnames |
| gatewayApi.gateway.annotations | object | `{}` | Gateway annotations |
| gatewayApi.gateway.create | bool | `false` | Create a Gateway resource |
| gatewayApi.gateway.gatewayClassName | string | `""` | Name of the GatewayClass to use |
| gatewayApi.gateway.infrastructure | object | `{}` | Provider-specific infrastructure configuration |
| gatewayApi.gateway.labels | object | `{}` | Additional Gateway labels |
| gatewayApi.gateway.listeners | object | `{}` | Gateway listeners configuration |
| gatewayApi.httpRoute.annotations | object | `{}` | HTTPRoute annotations |
| gatewayApi.httpRoute.create | bool | `false` | Create an HTTPRoute resource |
| gatewayApi.httpRoute.filters | list | `[]` | Filters applied to the default generated rule. Ignored when custom rules are specified |
| gatewayApi.httpRoute.hostnames | list | `[]` | Hostnames the HTTPRoute should match |
| gatewayApi.httpRoute.labels | object | `{}` | Additional HTTPRoute labels |
| gatewayApi.httpRoute.parentRefs | list | `[]` | Parent references for the HTTPRoute. If empty and gateway.create is true, defaults to the created Gateway |
| gatewayApi.httpRoute.rules | list | `[]` | HTTPRoute rules. If empty, a default rule routing all traffic to the Weblate service is created |
| gatewayApi.httpRoute.timeouts | object | `{}` | Timeouts applied to the default generated rule. Ignored when custom rules are specified |
| gatewayApi.tlsRoute.annotations | object | `{}` | TLSRoute annotations |
| gatewayApi.tlsRoute.create | bool | `false` | Create a TLSRoute resource |
| gatewayApi.tlsRoute.hostnames | list | `[]` | SNI hostnames the TLSRoute should match |
| gatewayApi.tlsRoute.labels | object | `{}` | Additional TLSRoute labels |
| gatewayApi.tlsRoute.parentRefs | list | `[]` | Parent references for the TLSRoute. If empty and gateway.create is true, defaults to the created Gateway |
| gatewayApi.tlsRoute.rules | list | `[]` | TLSRoute rules. If empty, a default rule routing all traffic to the Weblate service is created |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"weblate/weblate"` |  |
| image.tag | string | `"2026.12.2.0@sha256:16900ec3e38ca194e097cb68af140a04a40b803b85f81f83db29a6e641d2bf39"` |  |
| imagePullSecrets | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hosts[0].host | string | `"chart-example.local"` |  |
| ingress.hosts[0].paths[0].path | string | `"/"` |  |
| ingress.hosts[0].paths[0].pathType | string | `"Prefix"` |  |
| ingress.ingressClassName | string | `""` |  |
| ingress.tls | list | `[]` |  |
| initContainers | list | `[]` | List of init containers to add to the pod. Values will be evaluated as Helm templates |
| labels | object | `{}` | custom labels |
| livenessProbe.failureThreshold | int | `10` |  |
| livenessProbe.initialDelaySeconds | int | `300` |  |
| livenessProbe.periodSeconds | int | `30` |  |
| livenessProbe.successThreshold | int | `1` |  |
| livenessProbe.timeoutSeconds | int | `5` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| pdb.create | bool | `false` |  |
| persistence.accessMode | string | `"ReadWriteOnce"` |  |
| persistence.enabled | bool | `true` |  |
| persistence.existingClaim | string | `""` | Use an existing volume claim |
| persistence.filestore_dir | string | `"/app/data"` |  |
| persistence.size | string | `"10Gi"` |  |
| podAnnotations | object | `{}` |  |
| podLabels | object | `{}` |  |
| podSecurityContext.enabled | bool | `true` |  |
| podSecurityContext.fsGroup | int | `1000` |  |
| postgresql.auth.database | string | `"weblate"` |  |
| postgresql.auth.enablePostgresUser | bool | `true` |  |
| postgresql.auth.existingSecret | string | `""` |  |
| postgresql.auth.postgresPassword | string | `"weblate"` |  |
| postgresql.auth.secretKeys.userPasswordKey | string | `"postgresql-password"` |  |
| postgresql.auth.userName | string | `""` |  |
| postgresql.enabled | bool | `true` |  |
| postgresql.global.security.allowInsecureImages | bool | `true` |  |
| postgresql.image.repository | string | `"bitnamilegacy/postgresql"` |  |
| postgresql.postgresqlHost | string | `None` | External postgres database endpoint, to be used if `postgresql.enabled == false` |
| postgresql.service.ports.postgresql | int | `5432` |  |
| readinessProbe.failureThreshold | int | `2` |  |
| readinessProbe.initialDelaySeconds | int | `60` |  |
| readinessProbe.periodSeconds | int | `30` |  |
| readinessProbe.successThreshold | int | `1` |  |
| readinessProbe.timeoutSeconds | int | `5` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| revisionHistoryLimit | int | `10` |  |
| secretAnnotations | object | `{}` |  |
| serverEmail | string | `""` | Sender for outgoing emails |
| service.annotations | object | `{}` |  |
| service.port | int | `80` |  |
| service.publishNotReadyAddresses | bool | `false` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.automountServiceAccountToken | bool | `false` | Automount service account token for kubernetes api access from pod |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `nil` |  |
| sidecars | list | `[]` | List of additional containers to add to the pod. Values will be evaluated as Helm templates |
| siteDomain | string | `"chart-example.local"` | Site domain |
| sitePrefix | string | `""` | Site Prefix (ex: /weblate) |
| siteTitle | string | `"Weblate"` |  |
| tolerations | list | `[]` |  |
| topologySpreadConstraints | list | `[]` |  |
| updateStrategy | string | `"Recreate"` |  |
| valkey.auth.aclUsers.default.passwordKey | string | `""` | Password key for the "default" valkey user |
| valkey.auth.aclUsers.default.permissions | string | `"~* &* +@all"` | ACL string for the "default" valkey user |
| valkey.auth.enabled | bool | `false` | Enable auth mechanism when set to true |
| valkey.auth.usersExistingSecret | string | `""` | Override with secret name of the secret containing passwords for valkey users |
| valkey.dataStorage.className | string | `""` | Specify storage class name to use non-default storage class |
| valkey.dataStorage.enabled | bool | `true` | Enables persistent storage when set to true |
| valkey.dataStorage.requestedSize | string | `"8Gi"` | Size of the persistent storage |
| valkey.enabled | bool | `true` | Deploy valkey instance when set to true |
| valkey.valkeyConfig | string | `"save 60 1\n"` | Contents of the configuration file for valkey |
