# common-services

![Version: 2.0.4](https://img.shields.io/badge/Version-2.0.4-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2.0](https://img.shields.io/badge/AppVersion-2.0-informational?style=flat-square)

A Helm chart for deploying RadiantOne Common Services on Kubernetes

See the repository root [`CHANGELOG.md`](../../CHANGELOG.md) for the full common-services **2.0.3** migration notes (Velero, CNPG, Flink, Alloy, Loki community, Nebula removal).

## What's New in 2.0.4

- Grafana chart `11.6.1` from `grafana-community`; Grafana itself stays at `11.5.1` unless `grafana.image.tag` is set
- Grafana rollout strategy `Recreate` (single ReadWriteOnce volume)
- Elasticsearch and Kibana `7.17.29`
- Curator retention for `connector.log`
- IDDM dashboard node memory tile fix
- CloudNativePG native backup (IDO-1252), all off by default: Barman Cloud Plugin `0.16` (chart `plugin-barman-cloud` `0.9.0`),
  optional cert-manager `v1.21.3`, optional x509-certificate-exporter `4.2.6`, ObjectStore CRD through `crds-installer`.
  See [Barman Cloud Plugin (CNPG backup)](#barman-cloud-plugin-cnpg-backup)
- Grafana dashboards for CloudNativePG (folder `Database`, when `cloudnative-pg.enabled`): Backup & WAL archiving, Cluster HA,
  Operator & Barman Cloud Plugin
- CloudNativePG alerting rules for Prometheus (`alerting_rules.yml`, generated from the IDO chart), commented out in
  `values.yaml`: uncomment them where the IDO clusters run. Shown in the *Active CNPG alerts* panel of these dashboards;
  Alertmanager stays disabled
- Loki log alerting rule `CNPGPoolerServerLoginFailing` (PgBouncer of a CloudNativePG Pooler cannot log in to
  PostgreSQL), off by default: `lokiRules.cnpgPooler.enabled` plus the Loki ruler block of `values.yaml`.
  See [Loki log alerting rules](#loki-log-alerting-rules)
- CloudNativePG chart `0.30.0` / operator `1.31.0`: one-time rolling restart of every PostgreSQL cluster when the operator
  is upgraded (see the root `CHANGELOG.md`)
- Loki chart `22.3.0` / app `3.7.11`: the gateway no longer routes Loki's operational endpoints (`/flush`, `/ring`,
  `/config`, ...), and its image moves to `docker.io/nginx/nginx-unprivileged`
- Alloy chart `1.17.0` / app `v1.23.0`
- Velero chart `12.2.6` / app `1.18.2` (unchanged)
- Flink Kubernetes Operator `1.16.1`: the operator configuration is mounted as `config.yaml` only
- Flink Kubernetes Operator metrics: the Prometheus reporter is enabled on port `9999`, where the pod annotations already
  pointed (`flink_k8soperator_*` series)

## What's New in 2.0.3

- Velero chart `12.2.0` / app `1.18.2` (AWS plugin `v1.14.4`)
- CloudNativePG chart `0.29.1` / operator `1.30.1`
- Flink Kubernetes Operator `1.15.0`
- Alloy chart `1.13.0` / app `v1.20.0` (DaemonSet topology unchanged)
- Loki migrated to `grafana-community/loki` chart `18.13.7` / app `3.7.8`
- Nebula Operator removed; remaining Nebula CRs/CRDs purged via `crds-installer`

### Automatic Metrics & Dashboards

Every enabled service now automatically:
- Exposes a Prometheus-compatible metrics endpoint
- Is scraped by Prometheus via service annotations
- Has a pre-configured Grafana dashboard

| Service | Metrics Port | Dashboard |
|---------|-------------|-----------|
| ArgoCD | 8082, 8083, 8084 | ✅ |
| Elasticsearch (exporter) | 9108 | ✅ |
| Fluent-bit | 2020 | ✅ |
| Grafana | 3000 | ✅ |
| HAProxy | 8404 | ✅ |
| Kibana | 9684 | ✅ |
| Loki | 3100 | ✅ |
| OpenSearch | 9200 | ✅ |
| PostgreSQL | 9187 | ✅ |
| Velero | 8085 | ✅ |
| Zookeeper | 9141 | ✅ |
| CloudNative-PG | 8080 | ✅ |
| Barman Cloud Plugin | 8080 | ✅ (CNPG Operator & Barman Cloud Plugin) |
| cert-manager (pod annotations) | 9402 | certificate expiry in the CNPG Operator & Barman Cloud Plugin dashboard |
| x509-certificate-exporter | 9793 | certificate expiry in the CNPG Operator & Barman Cloud Plugin dashboard |
| Alloy | 12345 | ✅ |
| Flink Operator | 9999 | ✅ (Flink jobs; the operator's own `flink_k8soperator_*` series have no dashboard yet) |

### Prometheus Scraping

Services are configured with standard annotations for Prometheus discovery:

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "<port>"
  prometheus.io/path: "/metrics"
```

### Dashboard Auto-Import

Grafana dashboards are automatically provisioned via ConfigMaps with the `grafana_dashboard: "1"` label. The Grafana sidecar discovers and imports them on startup.

## Barman Cloud Plugin (CNPG backup)

Native backup and WAL archiving of the CloudNativePG clusters of IDO go through the
[Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/) (CNPG-I). The plugin runs next to the CNPG operator,
in the same namespace (the release namespace), and injects a sidecar into each PostgreSQL pod that uses it. The IDO chart
creates the `ObjectStore` and the backups; this chart only provides the plugin and what it needs.

| Item | Value |
|------|-------|
| Plugin | `0.16.0`, chart `cnpg/plugin-barman-cloud` `0.9.0` |
| Images | Default: upstream `ghcr.io/cloudnative-pg/plugin-barman-cloud:v0.16.0`, sidecar `ghcr.io/cloudnative-pg/plugin-barman-cloud-sidecar:v0.16.0`. Radiant builds, to set in `plugin-barman-cloud.image` / `sidecarImage` (commented example in `values.yaml`): `radiantone/cgr-plugin-barman-cloud[-fips]:0.16`, `radiantone/cgr-plugin-barman-cloud-sidecar[-fips]:0.16` |
| Requires | CNPG operator `>= 1.30` (this chart: `1.31.0`), Kubernetes `>= 1.29`, `cloudnative-pg.enabled: true` |
| CRD | `objectstores.barmancloud.cnpg.io`, installed by the `crds-installer` Job |
| Objects | Deployment and ServiceAccount `barman-cloud`, Service `barman-cloud` (do not rename: the server certificate is issued for it), ConfigMap `plugin-barman-cloud-config`, ClusterRole `barman-cloud`, Service `barman-cloud-metrics` |
| Per cluster | One plugin per Kubernetes cluster, like the operator (cluster-scoped RBAC with fixed names) |

The operator and the plugin talk over mTLS with two Secrets, `barman-cloud-server-tls` and `barman-cloud-client-tls`. The
plugin Deployment mounts both unconditionally: without them its pod stays in `ContainerCreating`. Choose how they are
provided:

| Mode | Certificates | Values |
|------|--------------|--------|
| A | cert-manager (self-signed `Issuer`, 90 days, renewed 15 days before expiry) | `plugin-barman-cloud.certificate.create*: true` (default) |
| B | provided by hand, no cert-manager | `plugin-barman-cloud.certificate.create*: false`, plus `barmanCloudTls` or Secrets created outside the chart |

The chart refuses to render the plugin in mode A when the `cert-manager.io/v1` API is missing, and refuses
`barmanCloudTls.create: true` together with mode A.

### Mode A: plugin + cert-manager

cert-manager must run before the plugin is enabled: the plugin chart creates an `Issuer` and two `Certificate` objects, which
need the cert-manager CRDs and its admission webhook. Two upgrades:

```yaml
# 1st upgrade: cert-manager (its CRDs are installed by the crds-installer Job)
cloudnative-pg:
  enabled: true
cert-manager:
  enabled: true
```

```yaml
# 2nd upgrade, once cert-manager is ready (cmctl check api)
plugin-barman-cloud:
  enabled: true
```

If cert-manager already runs in the cluster, skip the first step and keep `cert-manager.enabled: false`. The cert-manager
chart keeps its default leader election namespace, `kube-system` (`cert-manager.global.leaderElection.namespace`).

Check: `kubectl -n <namespace> get certificate,secret | grep barman-cloud`.

### Mode B: plugin + certificates provided by hand

1. Create the two certificates. Each is self-signed, and `ca.crt` holds the certificate itself, as with the self-signed
   cert-manager `Issuer`. FIPS: curve P-256. Plan the rotation before `DAYS` ends.

   ```bash
   DAYS=365
   openssl req -x509 -nodes -days "$DAYS" \
     -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
     -subj "/CN=barman-cloud" \
     -addext "subjectAltName=DNS:barman-cloud" \
     -addext "extendedKeyUsage=serverAuth" \
     -keyout server.key -out server.crt
   openssl req -x509 -nodes -days "$DAYS" \
     -newkey ec -pkeyopt ec_paramgen_curve:P-256 \
     -subj "/CN=barman-cloud-client" \
     -addext "extendedKeyUsage=clientAuth" \
     -keyout client.key -out client.crt
   ```

   | Secret | Type | Keys | CN | SAN | Extended key usage |
   |--------|------|------|----|-----|--------------------|
   | `barman-cloud-server-tls` | `kubernetes.io/tls` | `tls.crt`, `tls.key`, `ca.crt` | `barman-cloud` | `DNS:barman-cloud` | `serverAuth` |
   | `barman-cloud-client-tls` | `kubernetes.io/tls` | `tls.crt`, `tls.key`, `ca.crt` | `barman-cloud-client` | — | `clientAuth` |

2. Provide the Secrets, in one of two ways. The chart never generates them, so Helm and ArgoCD render the same manifests.

   - **From values** (values file managed as a secret: SOPS, ArgoCD Vault plugin...). `caCrt` defaults to `tlsCrt`.

     ```yaml
     barmanCloudTls:
       create: true
       server:
         tlsCrt: |
           -----BEGIN CERTIFICATE-----
           ...
         tlsKey: |
           -----BEGIN PRIVATE KEY-----
           ...
       client:
         tlsCrt: |
           ...
         tlsKey: |
           ...
     ```

     or on the command line: `--set-file barmanCloudTls.server.tlsCrt=server.crt --set-file barmanCloudTls.server.tlsKey=server.key`
     (same for `client`).

   - **Outside the chart** (External Secrets, Vault, Sealed Secrets...), before the plugin is enabled. With kubectl:

     ```bash
     NS=<release namespace>
     kubectl -n "$NS" create secret generic barman-cloud-server-tls --type=kubernetes.io/tls \
       --from-file=tls.crt=server.crt --from-file=tls.key=server.key --from-file=ca.crt=server.crt
     kubectl -n "$NS" create secret generic barman-cloud-client-tls --type=kubernetes.io/tls \
       --from-file=tls.crt=client.crt --from-file=tls.key=client.key --from-file=ca.crt=client.crt
     ```

3. Enable the plugin without the cert-manager objects, and the certificate exporter:

   ```yaml
   cloudnative-pg:
     enabled: true
   plugin-barman-cloud:
     enabled: true
     certificate:
       createIssuer: false
       createClientCertificate: false
       createServerCertificate: false
   x509Exporter:
     enabled: true
   ```

4. **Rotation**, before expiry: create new certificates, replace both Secrets (values or external store), then restart the
   operator, so that it opens new connections with the new client certificate:

   ```bash
   kubectl -n <namespace> rollout restart deployment/cnpg
   ```

   The plugin needs no restart: it reads its mounted certificate at each TLS handshake, once the kubelet has refreshed the
   Secret volume (about a minute). Tested in the IDO lab with plugin 0.16 and CNPG 1.31: with no restart, and with only the
   operator restarted, the backups kept completing; restarting the plugin as well was not tried. It is optional and
   harmless (`kubectl -n <namespace> rollout restart deployment/barman-cloud`): WAL archiving runs in the sidecar of each
   PostgreSQL instance, not in the plugin Deployment, so it goes on during the restart. Source: ido-helm-chart
   `documentation/features/cnpg-backup-restore.md`, mode B, step 4 *Renewal*.

5. **Expiry monitoring**: there is no cert-manager metric in mode B. `x509Exporter.enabled: true` deploys
   `x509-certificate-exporter`, which reads the two Secrets above (by name, whoever created them) and exposes
   `x509_cert_not_after`. The upstream chart grants read access to Secrets in all namespaces; set
   `x509-certificate-exporter.secretsExporter.includeNamespaces` to the release namespace to limit what it scans.
   The `CNPGPluginCertExpiringSoon` rule reads it: warning 30 days before expiry, critical 7 days before.

### Metrics and dashboards

| Source | Scraped through | Metrics |
|--------|-----------------|---------|
| PostgreSQL instances and plugin sidecar | Service `<cluster>-metrics` of the IDO chart | `cnpg_*`, `barman_cloud_cloudnative_pg_io_*` |
| CNPG operator | Service `cnpg-operator-metrics` | controller-runtime, webhooks |
| Barman Cloud Plugin | Service `barman-cloud-metrics` (`--metrics-bind-address=:8080 --metrics-secure=false`) | controller-runtime |
| cert-manager (mode A) | pod annotations of the cert-manager chart | `certmanager_certificate_expiration_timestamp_seconds` |
| x509-certificate-exporter (mode B) | Service `x509-certificate-exporter` | `x509_cert_not_after` |
| PVC usage | kubelet (`kubernetes-nodes` job) | `kubelet_volume_stats_*` |

Dashboards, Grafana folder `Database`, rendered when `grafana.enabled` and `cloudnative-pg.enabled`:

| Dashboard | File | Content |
|-----------|------|---------|
| CNPG - Backup & WAL archiving | `dashboards/cnpg/cnpg-backup-wal.json` | last backup, recovery window, current RPO, WAL waiting for archive, archive failures, WAL volume, replication slots |
| CNPG - Cluster HA | `dashboards/cnpg/cnpg-cluster-ha.json` | instances, streaming and synchronous standbys, nodes used, fencing, replication lag, primary start time, workload, data volume |
| CNPG - Operator & Barman Cloud Plugin | `dashboards/cnpg/cnpg-operator-plugin.json` | health and restarts, reconciliation, webhooks, plugin certificate expiry, images, PostgreSQL versions |

Each dashboard has an **Active CNPG alerts** panel (`ALERTS{alertname=~"CNPG.*"}`). Alertmanager stays disabled: alerts
show in Prometheus and in this panel, nobody is notified.

The rules (25, groups `cnpg-analytics-db`, `cnpg-observation-db`, `cnpg-plugin`) are in
`prometheus.serverFiles."alerting_rules.yml"` of `values.yaml`, commented out: until the block is uncommented (or copied into
the environment values file), the panels stay empty. They are generated from the single source of the IDO chart,
which also renders them as a PrometheusRule: in ido-helm-chart, `cd dev && task cnpg:alerts:eoc` writes the values block,
`task cnpg:alerts:test` runs promtool. Do not edit them here; regenerate and replace the block, keeping it commented out. The certificate rule has
both variants, cert-manager (mode A) and x509-certificate-exporter (mode B). Every rule stays silent where the IDO
clusters do not run. `CNPGNoPrimary` fires for a namespace whose `<cluster>-metrics` target is down, or was seen during the
last 24 hours and is gone now (no pod labelled primary). It resolves by itself 24 hours after the target disappeared, even
if nothing was fixed, and it fires for those 24 hours after a planned uninstall of IDO from a namespace. It does not see a
cluster that never had a primary. Runbook links are paths in the ido-helm-chart repository
(`/documentation/runbooks/...#anchor`).

kube-state-metrics is disabled in this chart, so the dashboards do not use `kube_*` metrics. When the IDO
`<cluster>-metrics` Service selects the primary only, replication is shown from the primary (`pg_stat_replication`) and the
standby-side panels stay empty.

## Loki log alerting rules

Some failures show only in the logs. The Loki ruler evaluates the rule files of `loki-rules/`, each rendered as a
ConfigMap (label `loki_rule`) that the rules sidecar of the Loki backend copies to `/rules/<tenant>/`. Off by default
(opt-in), like the CNPG Prometheus rules: the Loki ruler is not configured until an environment asks for it.

| Rule | File | Switch | Fires when |
|------|------|--------|------------|
| `CNPGPoolerServerLoginFailing` (critical) | `loki-rules/cnpg-pooler.yaml` | `lokiRules.cnpgPooler.enabled` | A PgBouncer Pod of a CloudNativePG Pooler keeps logging `server login has been failing` or `certificate verify failed` |

`CNPGPoolerServerLoginFailing` covers what the IDO chart's metric rules cannot see: the CNPG 1.31 PgBouncer exporter has no
login-failure counter, so a pooler that can no longer log in to PostgreSQL (CA or server certificate rotated, wrong password,
`pg_hba`) goes unnoticed while every client through it fails. Query, per Pod:

```logql
sum by (namespace, pod) (
  count_over_time({container="pgbouncer"} |~ "server login has been failing|certificate verify failed" [2m])
) > 0
```

`for: 5m`: it fires once the lines keep coming for about 3 minutes (no gap of 2 minutes or more) and resolves about 2
minutes after the last one. A failover logs the same cached error for a few seconds; replayed on the PgBouncer logs of 18
lab failovers, the rule never fires. A primary that stays away is `CNPGNoPrimary`'s job. Severity, labels and annotations
follow `CNPGPoolerDown` of the IDO chart; `runbook_url` is a path in the ido-helm-chart repository
(`/documentation/runbooks/cnpg-pooler-troubleshooting.md#p4-pgbouncer-cannot-log-in-to-postgresql`).

**Enable** it in the environment values file, where the IDO CloudNativePG Poolers run and Loki is enabled:

```yaml
loki:
  ruler:
    enabled: true
  sidecar:
    rules:
      folderAnnotation: k8s-sidecar-target-directory
  loki:
    rulerConfig:
      rule_path: /var/loki/ruler-scratch
      storage:
        type: local
        local:
          directory: /rules
      remote_write:
        enabled: true
        clients:
          prometheus:
            url: http://prometheus-server/api/v1/write
lokiRules:
  cnpgPooler:
    enabled: true
```

The same blocks are in `values.yaml`, commented out. The render fails if `lokiRules.cnpgPooler.enabled` is set without
Loki, the ruler, local ruler storage on the sidecar folder, or the folder annotation. Enabling it restarts the Loki
backend, read and write Pods (the configuration checksum changes).

- **The Pooler logs must reach Loki.** Alloy collects a Pod only when it has the `radiantlogic.io/environment` label
  and the `logging.radiantlogic.io/enabled: "true"` annotation. The IDO chart (3.4.0) sets both on the Pooler Pods when
  its `logging.annotations.enabled` is true (opt-out `<cluster>.pooler.logging.annotations.disabled`); without them the
  rule never sees a line.
- **Tenant**: `lokiRules.tenant` (`fake`) is Loki's tenant while `loki.loki.auth_enabled` is false, the chart default
  (Loki then ignores the tenant header Alloy sends). With multi-tenancy on, set it to the tenant that holds the Pooler
  logs; one tenant only.
- **Where the alert shows**: `remote_write` sends the alert series (`ALERTS`) to Prometheus, which accepts remote write
  (`web.enable-remote-write-receiver`), so it appears in the *Active CNPG alerts* panels next to the metric rules. Without
  it, the alert is visible only in Loki (ruler API through the gateway, Grafana alert list). Alertmanager stays disabled:
  nobody is notified.
- With more than one backend replica, each one evaluates the rule unless ruler sharding is enabled.

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| pgodey | <pgodey@radiantlogic.com> | <https://www.radiantlogic.com> |

## Requirements

Kubernetes: `>=1.24.0-0`

| Repository | Name | Version |
|------------|------|---------|
| https://argoproj.github.io/argo-helm | argo-cd | 7.8.0 |
| https://charts.bitnami.com/bitnami | postgresql | 12.1.3 |
| https://charts.bitnami.com/bitnami | zookeeper | 11.0.0 |
| https://cloudnative-pg.github.io/charts | cloudnative-pg | 0.30.0 |
| https://cloudnative-pg.github.io/charts | plugin-barman-cloud | 0.9.0 |
| https://charts.jetstack.io | cert-manager | v1.21.3 |
| https://charts.enix.io | x509-certificate-exporter | 4.2.6 |
| https://downloads.apache.org/flink/flink-kubernetes-operator-1.16.1 | flink-kubernetes-operator | 1.16.1 |
| https://fluent.github.io/helm-charts | fluent-bit | 0.48.0 |
| https://grafana.github.io/helm-charts | alloy | 1.17.0 |
| https://grafana-community.github.io/helm-charts | grafana | 11.6.1 |
| https://grafana-community.github.io/helm-charts | loki | 22.3.0 |
| https://haproxytech.github.io/helm-charts | haproxy | 1.24.0 |
| https://helm.elastic.co | elasticsearch | 7.17.3 |
| https://helm.elastic.co | kibana | 7.17.3 |
| https://helm.otwld.com | velero-ui | 0.x.x |
| https://helm.runix.net | pgadmin4 | 1.13.8 |
| https://opensearch-project.github.io/helm-charts | opensearch | 2.16.1 |
| https://opensearch-project.github.io/helm-charts | opensearch-dashboards | 2.14.0 |
| https://prometheus-community.github.io/helm-charts | prometheus | 20.2.1 |
| https://prometheus-community.github.io/helm-charts | prometheus-elasticsearch-exporter | 6.6.0 |
| https://vmware-tanzu.github.io/helm-charts | velero | 12.2.6 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| argo-cd | object | `{"applicationSet":{"enabled":false},"configs":{"params":{"server.insecure":true,"server.rootpath":"/argocd"}},"controller":{"nodeSelector":{}},"crds":{"keep":false},"dex":{"enabled":false},"enabled":true,"fullnameOverride":"argocd","notifications":{"enabled":false},"redis":{"nodeSelector":{}},"repoServer":{"nodeSelector":{}},"server":{"nodeSelector":{},"service":{"type":"NodePort"}}}` | -------------------  This section enables and configures Argo CD, a GitOps continuous delivery tool for Kubernetes.  Key Features: - Automated application deployment and synchronization from Git repositories - Declarative configuration using Kubernetes manifests - Visual UI for managing applications and observing their state - Optional integration with Dex for authentication and authorization - Customizable server settings (root path, security) - Node selector configuration for different Argo CD components  Note: Review and adjust settings for production environments. |
| backupManager | object | `{"affinity":{},"enabled":false,"env":{},"image":{"pullPolicy":"Always","repository":"radiantone/eoc-backup-manager","tag":"1.18.2"},"imagePullSecrets":[],"log":{"format":"json","level":"info"},"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"podsWaitTimeout":"5m","replicas":1,"resources":{"limits":{"cpu":"250m","memory":"512Mi"},"requests":{"cpu":"250m","memory":"256Mi"}},"securityContext":{},"service":{"containerPort":8080,"port":80,"type":"ClusterIP"},"tolerations":[],"webhook":{"backup":{"timeout":"1h","url":""},"enabled":false,"restore":{"timeout":"1h","url":""},"syncPeriod":"1m"}}` | --------------------------------------------------------------- |
| barmanCloudTls | object | `{"create":false,"server":{"tlsCrt":"","tlsKey":"","caCrt":""},"client":{"tlsCrt":"","tlsKey":"","caCrt":""}}` | Backup mode B: the barman-cloud-server-tls and barman-cloud-client-tls Secrets of the Barman Cloud Plugin, rendered from PEM values when create is true. Never generated. |
| cert-manager | object | `{"enabled":false,"crds":{"enabled":false},"nodeSelector":{},"webhook":{"nodeSelector":{}},"cainjector":{"nodeSelector":{}},"startupapicheck":{"nodeSelector":{}}}` | Optional cert-manager, issues the Barman Cloud Plugin certificates (backup mode A). Enable it in an upgrade before the plugin. CRDs installed by the crds-installer Job. |
| cloudnative-pg | object | `{"affinity":{},"config":{"create":true,"data":{"INHERITED_ANNOTATIONS":"meta.helm.sh/*, helm.sh/*","INHERITED_LABELS":"app.kubernetes.io/*, radiantlogic.io/*"},"name":"cnpg-controller-manager-config"},"enabled":false,"fullnameOverride":"cnpg","nodeSelector":{},"tolerations":[]}` | --------------------------------------------------------------- |
| curator | object | `{"client":{"certificate":"","client_cert":"","client_key":"","hosts":["elasticsearch-master"],"master_only":false,"password":"","port":9200,"ssl_no_validate":true,"timeout":300,"use_ssl":false,"username":""},"cronjob":{"annotations":{},"concurrencyPolicy":"","failedJobsHistoryLimit":"","jobRestartPolicy":"Never","labels":{},"schedule":"0 0 * * *","startingDeadlineSeconds":"","successfulJobsHistoryLimit":""},"dryrun":false,"enabled":true,"hooks":{"install":false,"upgrade":false},"logging":{"blacklist":["elasticsearch","urllib3"],"logfile":"","logformat":"default","loglevel":"INFO"},"logs":[{"name":"vds_server.log"},{"name":"vds_server_access.log"},{"name":"adap_access.log"},{"name":"adap.log"},{"name":"web.log"},{"name":"web_access.log"},{"name":"event.log"},{"name":"periodiccache.log"},{"name":"admin_rest_api_access.log"},{"name":"sync_engine.log"},{"name":"alerts.log"},{"name":"approvals_audit.log"},{"name":"scim.log"},{"name":"audit.log"},{"name":"internal-container.log"}],"nodeSelector":{},"pod":{"annotations":{}},"priorityClassName":"","psp":{"create":false},"rbac":{"enabled":false},"resources":{},"securityContext":{"runAsUser":16},"serviceAccount":{"annotations":{},"create":false}}` | ------------------ This section controls the behavior of Elasticsearch Curator, a tool for managing Elasticsearch indices. Curator can perform actions like deleting, closing, or creating indices based on configured filters. |
| curator.client | object | `{"certificate":"","client_cert":"","client_key":"","hosts":["elasticsearch-master"],"master_only":false,"password":"","port":9200,"ssl_no_validate":true,"timeout":300,"use_ssl":false,"username":""}` | --------------------------- Specify the connection details for your Elasticsearch cluster. |
| curator.cronjob.schedule | string | `"0 0 * * *"` | ------------------------ Configure the Kubernetes CronJob that will trigger Curator actions. Cron schedule (e.g., every day) |
| curator.logging.loglevel | string | `"INFO"` | ---------------------------- Customize how Curator logs its activities. Set the desired log level (DEBUG, INFO, WARNING, ERROR, CRITICAL) |
| elasticsearch | object | `{"clusterHealthCheckParams":"wait_for_status=yellow&timeout=60s","enabled":true,"nodeSelector":{},"replicas":1,"volumeClaimTemplate":{"resources":{"requests":{"storage":"30Gi"}}}}` | ---------------------------------  This section enables deployment of an Elasticsearch cluster and Kibana for log management and visualization.  Key Features: - Single-node Elasticsearch cluster (customizable replica count) - Persistent storage for Elasticsearch data - Kibana instance with customizable base path and telemetry settings - Configurable node selectors for pod placement  Important Considerations: - Adjust storage size (`volumeClaimTemplate.resources.requests.storage`) to match your needs. - Modify `clusterHealthCheckParams` based on your cluster's expected health status and timeout. |
| fluent-bit | object | `{"aggregators":[],"enabled":false,"existingConfigMap":"fluent-bit-config","flush":1,"fullnameOverride":"fluent-bit","logLevel":"info","logs":[{"aggregators":["elasticsearch"],"enable":true,"name":"eoc-backend","path":"/var/log/containers/eoc-backend-*.log","refresh_interval":10},{"aggregators":["elasticsearch"],"enable":true,"name":"eoc-orchestrator","path":"/var/log/containers/eoc-orchestrator-*.log","refresh_interval":10},{"aggregators":["elasticsearch"],"enable":true,"name":"sdc","path":"/var/log/containers/sdc-*.log","refresh_interval":10},{"aggregators":["elasticsearch"],"enable":true,"name":"client-router","path":"/var/log/containers/client-*.log","refresh_interval":10},{"aggregators":["elasticsearch"],"enable":true,"name":"tunnel","path":"/var/log/containers/r1tunnel*.log","refresh_interval":10}],"metricsPort":2020,"nodeSelector":{},"outputSearchHost":"elasticsearch-master","outputSearchType":"es","prometheusRule":{"enabled":false},"service":{"type":"ClusterIP"},"serviceMonitor":{"enabled":false}}` | ---------------------- This section controls the deployment and configuration of Fluent Bit, a lightweight and high-performance log processor and forwarder. Enable/Disable Fluent Bit: Set `enabled` to `true` to deploy Fluent Bit. Node Selection (Optional): Use `nodeSelector` to schedule Fluent Bit pods onto specific nodes. Log Sources (Required): Define a list of log sources that Fluent Bit should collect.    - For each source, specify:        - `name`: A descriptive name for the log source.        - `enable`: Whether to collect logs from this source (`true` or `false`).        - `path`: The path to the log files (use wildcards like `*`).        - `refresh_interval`: How often Fluent Bit checks for new log data (in seconds). Output Destination (Required): Configure where Fluent Bit should send the collected logs.    - `outputSearchHost`: Hostname or IP of your Elasticsearch (or OpenSearch) cluster.    - `outputSearchType`:  Choose either "es" for Elasticsearch or "opensearch". Fluent Bit Configuration (Optional): Fine-tune Fluent Bit's behavior.    - `fullnameOverride`: Customize the name of Fluent Bit resources (e.g., DaemonSet).    - `flush`: How often Fluent Bit sends logs to the output destination (in seconds).    - `logLevel`:  Logging verbosity ("info", "debug", etc.).    - `metricsPort`: Port for exposing Fluent Bit metrics. Service (Optional): Expose Fluent Bit's metrics or other ports via a Kubernetes Service. Monitoring (Optional):    - `prometheusRule`: Enable to create a PrometheusRule for Fluent Bit metrics.    - `serviceMonitor`: Enable to create a ServiceMonitor to scrape Fluent Bit metrics with Prometheus Operator. Existing ConfigMap (Optional): If you have a pre-existing ConfigMap with custom Fluent Bit configuration, specify its name here. |
| grafana | object | `{"dashboardProviders":{"dashboardproviders.yaml":{"apiVersion":1,"providers":[{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"fid","options":{"path":"/var/lib/grafana/dashboards/fid"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"zookeeper","options":{"path":"/var/lib/grafana/dashboards/zookeeper"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"elasticsearch","options":{"path":"/var/lib/grafana/dashboards/elasticsearch"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"service-status","options":{"path":"/var/lib/grafana/dashboards/service-status"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-service-status","options":{"path":"/var/lib/grafana/dashboards/ia-service-status"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ida","options":{"path":"/var/lib/grafana/dashboards/ida"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-controller-beam","options":{"path":"/var/lib/grafana/dashboards/ia-controller-beam"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-controller-ecto","options":{"path":"/var/lib/grafana/dashboards/ia-controller-ecto"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-controller-oban","options":{"path":"/var/lib/grafana/dashboards/ia-controller-oban"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-controller-phoenix","options":{"path":"/var/lib/grafana/dashboards/ia-controller-phoenix"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-data-ingestion","options":{"path":"/var/lib/grafana/dashboards/ia-data-ingestion"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-extractor-webapp","options":{"path":"/var/lib/grafana/dashboards/ia-extractor-webapp"},"orgId":1,"type":"file","updateIntervalSeconds":10},{"allowUiUpdates":true,"disableDeletion":false,"editable":true,"folder":"","name":"ia-governance-portal","options":{"path":"/var/lib/grafana/dashboards/ia-governance-portal"},"orgId":1,"type":"file","updateIntervalSeconds":10}]}},"dashboardsConfigMaps":{"elasticsearch":"audit-logs-elastic-dashboard","fid":"fid-dashboard","ia-controller-beam":"ia-controller-beam-dashboard","ia-controller-ecto":"ia-controller-ecto-dasboard","ia-controller-oban":"ia-controller-oban-dashboard","ia-controller-phoenix":"ia-controller-phoenix-dashboard","ia-data-ingestion":"ia-data-ingestion-dashboard","ia-extractor-webapp":"ia-extractor-webapp-dashboard","ia-governance-portal":"ia-governance-portal-dashboard","ia-service-status":"ia-service-status-dashboard","ida":"ia-dashboard","service-status":"service-status-dashboard","zookeeper":"zookeeper-dashboard"},"datasources":{"datasources.yaml":{"apiVersion":1,"datasources":[{"access":"proxy","isDefault":true,"name":"Prometheus","type":"prometheus","url":"http://prometheus-server"},{"access":"proxy","database":"vds_server_access.log*","isDefault":false,"jsonData":{"esVersion":"7.17.3","logLevelField":"fields.level","logMessageField":"message","maxConcurrentShardRequests":5,"timeField":"@timestamp"},"name":"Elasticsearch","password":"","readonly":true,"type":"elasticsearch","url":"http://elasticsearch-master:9200","user":""},{"access":"proxy","isDefault":false,"jsonData":{"esVersion":70,"interval":"Daily","timeField":"@timestamp"},"name":"OpenSearch","readonly":true,"type":"opensearch","url":"http://opensearch-cluster-master:9200"}]}},"enabled":true,"fullnameOverride":"grafana","grafana.ini":{"analytics":{"check_for_updates":false},"auth.anonymous":{"enabled":true,"org_role":"Viewer"},"live":{"allowed_origins":"*"},"log":{"mode":"console"},"log.console":{"format":"text","level":"info"},"panels":{"disable_sanitize_html":true},"security":{"allow_embedding":true},"server":{"root_url":"%(protocol)s://%(domain)s/eoc-backend/grafana","serve_from_sub_path":true},"smtp":{"enabled":true,"from_address":"saas@radiantlogic.com","host":"smtp-server:25"}},"nodeSelector":{},"persistence":{"enabled":true,"size":"8Gi"}}` | -------------------  This section deploys and configures a Grafana instance, including:  - Persistent storage for dashboards and data - Data sources for Prometheus, Elasticsearch, Alertmanager, and OpenSearch - Dashboard provisioning from files (with customizable update intervals) - Configurable settings in `grafana.ini` (e.g., root URL, authentication) - Ability to override the Grafana name (`fullnameOverride`) - Configurable node selection and persistent storage options - Email (SMTP) setup for notifications (if enabled)  Note: Ensure correct data source URLs and credentials. Place dashboard JSON files in the specified directories. |
| haproxy | object | `{"config":"defaults\n  timeout connect 10s\n  timeout client 30s\n  timeout server 30s\n  log global\n  mode http\n  option httplog\n  maxconn 3000\nfrontend http-in\n  bind *:80\n\n  stats enable\n  stats refresh 30s\n  stats show-node\n  stats uri /stats\n  monitor-uri /healthz\n\n  # Remove unnecessary headers\n  http-response del-header Server\n  http-response del-header X-Powered-By\n  http-response del-header X-AspNetMvc-Version\n  http-response del-header X-AspNet-Version\n  http-response del-header X-Drupal-Cache\n  http-response del-header X-Drupal-Dynamic-Cache\n  http-response del-header X-Generator\n  http-response del-header X-Runtime\n  http-response del-header X-Rack-Cache\n\n  # Add security headers\n  http-response set-header Strict-Transport-Security \"max-age=16000000; includeSubDomains; preload;\"\n  http-response set-header X-Frame-Options \"SAMEORIGIN\"\n  http-response set-header X-Content-Type-Options \"nosniff\"\n  http-response set-header Referrer-Policy no-referrer-when-downgrade\n  http-response set-header X-XSS-Protection 1;mode=block\n  http-response set-header Permissions-Policy interest-cohort=()\n\n\n  # routing\n  {{- if ((.Values.route).argocd | default false) }}\n  use_backend argocd_backend if { path /argocd } or { path_beg /argocd/ }\n  {{- end }}\n  {{- if ((.Values.route).grafana | default false) }}\n  use_backend grafana_backend if { path /grafana } or { path_beg /grafana/ }\n  {{- end }}\n  {{- if ((.Values.route).prometheus | default false) }}\n  use_backend prometheus_backend if { path /prometheus } or { path_beg /prometheus/ }\n  {{- end }}\n  {{- if ((.Values.route).pushgateway | default false) }}\n  use_backend pushgateway_backend if { path /pushgateway } or { path_beg /pushgateway/ }\n  {{- end }}\n  {{- if ((.Values.route).kibana | default false) }}\n  use_backend kibana_backend if { path /kibana } or { path_beg /kibana/ }\n  {{- end }}\n  {{- if ((.Values.route).elasticsearch | default false) }}\n  use_backend elasticsearch_backend if { path /elasticsearch } or { path_beg /elasticsearch/ }\n  {{- end }}\n  {{- if ((.Values.route).pgadmin4 | default false) }}\n  use_backend pgadmin4_backend if { path /pgadmin4 } or { path_beg /pgadmin4/ }\n  {{- end }}\n  {{- if ((.Values.route).slamd | default false) }}\n  use_backend slamd_backend if { path /slamd } or { path_beg /slamd/ }\n  {{- end }}\n  {{- if ((.Values.route).shellinabox | default false) }}\n  use_backend shellinabox_backend if { path /shellinabox } or { path_beg /shellinabox/ }\n  {{- end }}\n  {{- if ((.Values.route).eocui | default false) }}\n  use_backend eocui_backend if { path /eoc } or { path_beg /eoc/ }\n  {{- end }}\n  {{- if ((.Values.route).eocapi | default false) }}\n  use_backend eocapi_backend if { path /eoc-backend } or { path_beg /eoc-backend/ }\n  {{- end }}\n  {{- if ((.Values.route).sdccui | default false) }}\n  use_backend sdcapi_backend if { path /sdc } or { path_beg /sdc/ }\n  {{- end }}\n  {{- if ((.Values.route).opensearchdashboards | default false) }}\n  use_backend opensearchdashboards_backend if { path /opensearch-dashboards } or { path_beg /opensearch-dashboards/ }\n  {{- end }}\n  {{- if ((.Values.route).opensearch | default false) }}\n  use_backend opensearch_backend if { path /opensearch } or { path_beg /opensearch/ }\n  {{- end }}\n\n# backends\n{{- if ((.Values.route).argocd | default false) }}\nbackend argocd_backend\n  server argocd argocd-server:80 check\n{{- end }}\n{{- if ((.Values.route).grafana | default false) }}\nbackend grafana_backend\n  http-request set-path %[path,regsub(^/grafana/?,/)]\n  server grafana grafana:80 check\n{{- end }}\n{{- if ((.Values.route).prometheus | default false) }}\nbackend prometheus_backend\n  http-request set-path %[path,regsub(^/prometheus/?,/)]\n  server prometheus prometheus-server:80 check\n{{- end }}\n{{- if ((.Values.route).pushgateway | default false) }}\nbackend pushgateway_backend\n  http-request set-path %[path,regsub(^/pushgateway/?,/)]\n  server pushgateway prometheus-pushgateway:9091 check\n{{- end }}\n{{- if ((.Values.route).kibana | default false) }}\nbackend kibana_backend\n  http-request set-path %[path,regsub(^/kibana/?,/)]\n  server kibana kibana:5601 check\n{{- end }}\n{{- if ((.Values.route).elasticsearch | default false) }}\nbackend elasticsearch_backend\n  http-request set-path %[path,regsub(^/elasticsearch/?,/)]\n  server elasticsearch elasticsearch-master:9200 check\n{{- end }}\n{{- if ((.Values.route).pgadmin4 | default false) }}\nbackend pgadmin4_backend\n  server pgadmin4 pgadmin4:80 check\n{{- end }}\n{{- if ((.Values.route).slamd | default false) }}\nbackend slamd_backend\n  server slamd slamd:80 check\n{{- end }}\n{{- if ((.Values.route).shellinabox | default false) }}\nbackend shellinabox_backend\n  http-request set-path %[path,regsub(^/shellinabox/?,/)]\n  server shellinabox shellinabox:8080 check\n{{- end }}\n{{- if ((.Values.route).eocui | default false) }}\nbackend eocui_backend\n  server eocui eoc-ui-service:80 check\n{{- end }}\n{{- if ((.Values.route).eocapi | default false) }}\nbackend eocapi_backend\n  server eocapi eoc-backend-service:80 check\n{{- end }}\n{{- if ((.Values.route).sdccui | default false) }}\nbackend sdcapi_backend\n  server sdcapi sdc-agent:80 check\n{{- end }}\n{{- if ((.Values.route).opensearchdashboards | default false) }}\nbackend opensearchdashboards_backend\n  #http-request set-path %[path,regsub(^/opensearch-dashboards/?,/)]\n  server opensearchdashboards opensearch-dashboards:5601 check\n{{- end }}\n{{- if ((.Values.route).opensearch | default false) }}\nbackend opensearch_backend\n  http-request set-path %[path,regsub(^/opensearch/?,/)]\n  server opensearch opensearch-cluster-master:9200 check\n{{- end }}\n","enabled":true,"fullnameOverride":"haproxy","nodeSelector":{},"route":{"argocd":true,"elasticsearch":false,"eocapi":false,"eocui":false,"grafana":true,"kibana":true,"opensearch":false,"opensearchdashboards":false,"pgadmin4":false,"prometheus":false,"pushgateway":false,"sdcapi":false,"shellinabox":false,"slamd":false},"service":{"type":"NodePort"}}` | -------------------  This section configures HAProxy as an API gateway for internal services. It provides:   - Load balancing and routing for enabled services   - Basic security headers and connection timeouts   - Stats and health check endpoints   - Customization through the 'route' section (toggle services on/off)   - Fine-grained backend configuration using templating  Note: Ensure correct service names and ports in the backend definitions. |
| ingress | object | `{"annotations":{},"className":"alb","enabled":false,"hosts":[{"host":"chart-example.local","paths":["/"]}],"tls":[]}` | -------------------------------------- This section defines an Ingress resource to manage external access to services within your Kubernetes cluster. Key Features: - `className`: Specifies the Ingress controller to use ("alb" in this case, likely for AWS Application Load Balancer). - `hosts`: Lists the hostnames that the Ingress should respond to. - `paths`: Defines the URL paths that are routed to the corresponding services. - `tls`: Configures TLS certificates for secure HTTPS communication (optional). Note: Ensure the specified Ingress controller is installed and that the TLS configuration (if used) is valid. |
| kibana.enabled | bool | `true` |  |
| kibana.fullnameOverride | string | `"kibana"` |  |
| kibana.healthCheckPath | string | `"/eoc-backend/kibana"` |  |
| kibana.kibanaConfig."kibana.yml" | string | `"server.basePath: \"/eoc-backend/kibana\"\nserver.publicBaseUrl: http://kibana.{{ .Release.Namespace }}.svc.cluster.local:5601/eoc-backend/kibana\ntelemetry.optIn: false\nsecurity.showInsecureClusterWarning: false\nserver.rewriteBasePath: true\nserver.compression.enabled: true\nserver.requestId.allowFromAnyIp: true\n"` |  |
| kibana.nodeSelector | object | `{}` |  |
| lokiRules | object | `{"tenant":"fake","cnpgPooler":{"enabled":false}}` | Loki log alerting rules (`loki-rules/`). `cnpgPooler.enabled` loads `CNPGPoolerServerLoginFailing`; needs the Loki ruler block (see Loki log alerting rules). `tenant`: the Loki tenant whose logs the rules read, `fake` while `loki.loki.auth_enabled` is false. |
| nodeSelector | object | `{}` |  |
| opensearch | object | `{"clusterName":"opensearch-cluster","enabled":false,"extraEnvs":[{"name":"DISABLE_SECURITY_PLUGIN","value":"true"},{"name":"DISABLE_INSTALL_DEMO_CONFIG","value":"true"}],"fullnameOverride":"opensearch","masterService":"opensearch-cluster-master","nodeGroup":"master","nodeSelector":{},"persistence":{"size":"30Gi"},"podSecurityContext":{"fsGroup":1000,"runAsUser":1000},"rbac":{"create":false,"serviceAccountAnnotations":{},"serviceAccountName":""},"replicas":1,"service":{"annotations":{},"httpPortName":"http","nodePort":"","transportPortName":"transport","type":"ClusterIP"},"singleNode":true}` | ---------------------- This section controls the deployment of an OpenSearch cluster and its accompanying dashboard.  Key Settings:   - `enabled`: Set to `true` to deploy OpenSearch (and optionally OpenSearch Dashboards).   - `singleNode`: If `true`, a single-node cluster is created for development/testing.   - `replicas`: Number of data replicas for each primary shard (for high availability and scalability).   - `persistence.size`: Size of the persistent volume for storing OpenSearch data. |
| opensearch-dashboards.config."opensearch_dashboards.yml" | string | `"server:\n  basePath: \"/opensearch-dashboards\"\n  rewriteBasePath: true\n"` |  |
| opensearch-dashboards.enabled | bool | `false` |  |
| opensearch-dashboards.extraEnvs[0].name | string | `"DISABLE_SECURITY_DASHBOARDS_PLUGIN"` |  |
| opensearch-dashboards.extraEnvs[0].value | string | `"true"` |  |
| opensearch-dashboards.fullnameOverride | string | `"opensearch-dashboards"` |  |
| opensearch-dashboards.nodeSelector | object | `{}` |  |
| opensearch-dashboards.opensearchHosts | string | `"http://opensearch-cluster-master:9200"` |  |
| opensearch-dashboards.plugins.enabled | bool | `false` |  |
| opensearch-dashboards.plugins.installList | list | `[]` |  |
| opensearch-dashboards.replicaCount | int | `1` |  |
| opensearch-dashboards.service.annotations | object | `{}` |  |
| opensearch-dashboards.service.httpPortName | string | `"http"` |  |
| opensearch-dashboards.service.labels | object | `{}` |  |
| opensearch-dashboards.service.loadBalancerIP | string | `""` |  |
| opensearch-dashboards.service.loadBalancerSourceRanges | list | `[]` |  |
| opensearch-dashboards.service.nodePort | string | `""` |  |
| opensearch-dashboards.service.port | int | `5601` |  |
| opensearch-dashboards.service.type | string | `"ClusterIP"` |  |
| pgadmin4 | object | `{"enabled":true,"env":{"contextPath":"/pgadmin4"},"fullnameOverride":"pgadmin4","nodeSelector":{},"persistentVolume":{"enabled":false}}` | --------------------  This section enables deployment of pgAdmin4, a web-based administration tool for PostgreSQL databases.  Key Features: - Single-pod deployment of pgAdmin4 - Configurable context path for web access - Option to enable persistent storage for configuration data - Customizable node selection for pod placement  Note: Persistent storage is disabled by default. Enable it if you need to preserve pgAdmin4 configuration data across pod restarts. |
| plugin-barman-cloud | object | `{"enabled":false,"fullnameOverride":"barman-cloud","crds":{"create":false},"additionalArgs":["--metrics-bind-address=:8080","--metrics-secure=false"],"certificate":{"createIssuer":true,"createClientCertificate":true,"createServerCertificate":true},"resources":{},"nodeSelector":{},"tolerations":[],"affinity":{}}` | Barman Cloud Plugin 0.16 for CloudNativePG (native backup and WAL archiving). Needs cloudnative-pg.enabled. ObjectStore CRD installed by the crds-installer Job. |
| postgresql | object | `{"databases":{"eoc":{"databaseName":"eocdb","password":"TSXojYsPF4AeZgTq","schema":"eoc","user":"eocadmin"},"sdc":{"databaseName":"agentsdb","password":"iJukleKLG9fNihIQ","schema":"agents","user":"agentsadmin"}},"enabled":true,"fullnameOverride":"postgresql","primary":{"initdb":{"scriptsConfigMap":"postgres-init-script"},"nodeSelector":{},"persistence":{"size":"10Gi"}}}` | -------------------------------  This section enables deployment and configuration of a PostgreSQL database cluster.  Key Features: - Single-node PostgreSQL deployment (can be expanded in more advanced scenarios) - Persistent storage for database data - Customizable initialization scripts via ConfigMap - Predefined databases for EOC and SDC applications - Option to configure backups to S3 (commented out by default)  Important Considerations: - Adjust storage size (`persistence.size`) to match your needs. - Securely manage database credentials (e.g., using Kubernetes Secrets). - If enabling backups, ensure proper S3 configuration and credentials. |
| prometheus | object | `{"alertmanager":{"enabled":false},"configmapReload":{"prometheus":{"enabled":false}},"enabled":true,"kubeStateMetrics":{"enabled":false},"nodeExporter":{"enabled":false},"pushgateway":{"extraArgs":{"web.enable-admin-api":true},"fullnameOverride":"prometheus-pushgateway","nodeSelector":{}},"server":{"extraFlags":["web.enable-lifecycle","web.route-prefix=/","web.external-url=http://prometheus-server/prometheus/","web.enable-admin-api"],"fullnameOverride":"prometheus-server","nodeSelector":{},"persistentVolume":{"size":"8Gi"},"statefulSet":{"enabled":true}}}` | --------------------------------------  This section enables deployment and configuration of Prometheus components:  - Prometheus Server: Core time-series database for metrics collection and querying. - Pushgateway (Optional):  Allows ephemeral and batch jobs to expose metrics. - Node Exporter, Kube State Metrics, Alertmanager (Optional): Additional components for node-level metrics, Kubernetes state metrics, and alerting respectively.  Key Features: - Customizable flags for Prometheus Server - Persistent storage options for Prometheus Server - Ability to enable/disable individual components - Configurable nodeSelectors for pod placement  Note: Ensure correct external URL for Prometheus Server and adjust storage as needed. |
| shellinabox | object | `{"affinity":{},"enabled":true,"image":{"pullPolicy":"IfNotPresent","repository":"sspreitzer/shellinabox","tag":"ubuntu"},"imagePullSecrets":[],"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"replicaCount":1,"resources":{},"securityContext":{},"service":{"port":8080,"type":"ClusterIP"},"tolerations":[]}` | ----------------------  This section enables deployment of Shellinabox, a web-based SSH terminal emulator.  Key Features: - Single-pod deployment of Shellinabox - Customizable Docker image repository and tag - Configurable service type and port for access - Optional settings for pod and container security - Resource management options for CPU and memory - Node selection, tolerations, and affinity controls for pod scheduling  Note: Review and adjust security settings based on your environment's requirements. |
| slamd | object | `{"affinity":{},"autoscaling":{"enabled":false,"maxReplicas":100,"minReplicas":1,"targetCPUUtilizationPercentage":80},"client":{"affinity":{},"autoscaling":{"enabled":false,"maxReplicas":100,"minReplicas":1,"targetCPUUtilizationPercentage":80},"image":{"pullPolicy":"IfNotPresent","repository":"pgodey/slamd-client","tag":"latest"},"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"replicaCount":0,"resources":{},"securityContext":{},"tolerations":[]},"enabled":true,"image":{"pullPolicy":"IfNotPresent","repository":"pgodey/slamd","tag":"latest"},"imagePullSecrets":[],"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"replicaCount":1,"resources":{},"securityContext":{},"service":{"port":80,"type":"ClusterIP"},"tolerations":[]}` | ------------------  This section enables deployment of SLAMD, a tool for load testing and benchmarking LDAP directories.  Key Features: - Deploy SLAMD server and optionally client instances - Customize image versions and pull policies - Configure pod and container security settings - Define resource requests and limits for SLAMD components - Optionally enable autoscaling based on CPU utilization - Configure node selectors, tolerations, and affinity for pod placement  Note: Review and adjust settings according to your testing requirements. |
| smtp | object | `{"affinity":{},"enabled":true,"image":{"pullPolicy":"IfNotPresent","repository":"bytemark/smtp","tag":"latest"},"imagePullSecrets":[],"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"relay":{"enabled":true,"host":"smtp.sendgrid.net","password":"","port":"587","username":""},"replicaCount":1,"resources":{},"securityContext":{},"service":{"port":8080,"type":"ClusterIP"},"tolerations":[]}` | ----------------------  This section enables deployment of an SMTP relay container to send emails from within the Kubernetes cluster.  Key Features: - Single-pod deployment of SMTP relay - Configurable SMTP relay host, port, and authentication credentials - Customizable Docker image repository and tag - Configurable service type and port for access - Optional settings for pod and container security - Resource management options for CPU and memory - Node selection, tolerations, and affinity controls for pod scheduling  Note: Ensure correct SMTP relay credentials and adjust security settings based on your environment's requirements. |
| velero | object | `{"backupStorage":{"bucket":"","prefix":null,"region":"","validationFrequency":"1h"},"cleanUpCRDs":true,"configuration":{"backupStorageLocation":"nil","defaultBackupTTL":"168h","garbageCollectionFrequency":"1h","volumeSnapshotLocation":"nil"},"credentials":{"useSecret":false},"enabled":false,"fullnameOverride":"velero","initContainers":[{"image":"velero/velero-plugin-for-aws:v1.10.1","imagePullPolicy":"IfNotPresent","name":"velero-plugin-for-aws","volumeMounts":[{"mountPath":"/target","name":"plugins"}]}],"nodeSelector":{}}` | ----------------------------------------------  This section enables deployment of Velero, a Kubernetes backup and disaster recovery tool.  Key Features: - Backup and restore Kubernetes resources and persistent volumes - Scheduled backups with configurable frequency and retention policies - Support for various backup storage providers (e.g., AWS S3, Azure Blob Storage, etc.) - Plugin system for extending functionality  Key Configuration: - `backupStorage`: Define the storage location for backups (e.g., S3 bucket). - `credentials`: Configure credentials for the backup storage provider (if needed). - `defaultBackupTTL`: Set the default retention period for backups.  Note: Ensure proper configuration of backup storage and credentials for successful operation. |
| x509-certificate-exporter | object | `{"fullnameOverride":"x509-certificate-exporter","secretsExporter":{"includeSecrets":["barman-cloud-server-tls","barman-cloud-client-tls"],"includeNamespaces":[],"nodeSelector":{}},"hostPathsExporter":{"daemonSets":{}},"prometheusServiceMonitor":{"create":false},"prometheusRules":{"create":false},"service":{"annotations":{"prometheus.io/scrape":"true","prometheus.io/port":"9793","prometheus.io/path":"/metrics"}}}` | Configuration of the x509 certificate exporter (switch: x509Exporter.enabled). Watches the two Barman Cloud Plugin TLS Secrets. |
| x509Exporter.enabled | bool | `false` | Deploys x509-certificate-exporter: expiry metrics of the Barman Cloud Plugin certificates in backup mode B. |
| zookeeper.enabled | bool | `false` |  |
| zookeeper.fullnameOverride | string | `"zookeeper"` |  |
| zookeeper.nodeSelector | object | `{}` |  |
| zoonavigator | object | `{"affinity":{},"autoscaling":{"enabled":false,"maxReplicas":3,"minReplicas":1,"targetCPUUtilizationPercentage":80,"targetMemoryUtilizationPercentage":80},"enabled":false,"image":{"pullPolicy":"Always","repository":"elkozmon/zoonavigator","tag":"latest"},"imagePullSecrets":[],"nodeSelector":{},"podAnnotations":{},"podSecurityContext":{},"replicaCount":1,"resources":{},"securityContext":{},"service":{"port":80,"type":"ClusterIP"},"tolerations":[]}` | --------------------------  This section enables deployment of Zoo Navigator, a web-based tool for visualizing and managing Apache ZooKeeper clusters.  Key Features: - Single-pod deployment of Zoo Navigator - Configurable Docker image repository, tag, and pull policy - Service definition for exposing Zoo Navigator to the network - Optional settings for pod and container security - Resource limits and requests for CPU and memory - Optional horizontal autoscaling based on CPU/memory utilization - Node selector, tolerations, and affinity controls for pod scheduling  Note: Review and adjust settings according to your ZooKeeper cluster setup and requirements. |

----------------------------------------------

