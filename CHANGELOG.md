# Changelog

All notable changes to this Helm repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [common-services 2.0.4] — unreleased

### Scope

A small maintenance release on top of **common-services 2.0.3**. Existing environment `values.yaml` files
need no change: every change is in the chart's dependencies and defaults. Environments that pull images through a
registry mirror must add the new Loki gateway image (see *Dependency updates*).

| Component | 2.0.3 | 2.0.4 |
|---|---|---|
| Grafana chart | `8.10.0` (`grafana.github.io`) | `11.6.1` (`grafana-community.github.io`) |
| Grafana application | `11.5.1` (chart default) | `11.5.1` (pinned in `values.yaml`) |
| Grafana dashboard sidecar | `1.30.0` | `2.6.0` |
| Grafana rollout | `RollingUpdate` | `Recreate` |
| Elasticsearch | `7.17.25` | `7.17.29` |
| Kibana | `7.17.25` | `7.17.29` |
| Curator | 24 log prefixes | 25 (adds `connector.log`) |
| CloudNativePG | chart `0.29.1` / operator `1.30.1` | chart `0.30.0` / operator `1.31.0` |
| Loki | chart `18.13.7` / app `3.7.8` | chart `22.3.0` / app `3.7.11` |
| Alloy | chart `1.13.0` / app `v1.20.0` | chart `1.17.0` / app `v1.23.0` |
| Velero | chart `12.2.0` / app `1.18.2` | chart `12.2.6` / app `1.18.2` |
| Flink Kubernetes Operator | `1.15.0` | `1.16.1` |
| Barman Cloud Plugin (CNPG backup) | — | `0.16.0`, chart `plugin-barman-cloud` `0.9.0` (off by default) |
| cert-manager | — | chart `v1.21.3` (optional, off by default) |
| x509-certificate-exporter | — | chart `4.2.6` (optional, off by default) |
| CloudNativePG dashboards | — | 3 (when `cloudnative-pg.enabled`) |

### Grafana

- The grafana chart moved from `grafana.github.io` to `grafana-community.github.io`; the dependency now points
  at chart `11.6.1` there.
- `grafana.image.tag` is pinned to `11.5.1`, the application version the previous chart shipped, so the chart
  upgrade alone does not change Grafana. Environments that already set `grafana.image.tag` keep their value.
- `grafana.deploymentStrategy.type` is now `Recreate`. Grafana keeps its data on one ReadWriteOnce volume; with
  a rolling update the new pod can be scheduled on a different node while the old pod still holds the volume,
  and the rollout then waits forever. `Recreate` stops the old pod first, at the cost of a short Grafana
  outage during an upgrade.
- The chart's `grafana-test` test Pod, ConfigMap and ServiceAccount are no longer rendered.

### Elasticsearch and Kibana

- `elasticsearch.imageTag` and `kibana.imageTag` move from `7.17.25` to `7.17.29`, the latest 7.17 patch. The
  charts stay at `7.17.3`. Elasticsearch restarts as a rolling update; data stays on the same volume.

### Curator: `connector.log` retention

- Adds `- name: "connector.log"` to `curator.logs`, after `sync_engine.log`. The fid-exporter ships this index
  but Curator had no action for it, so its daily indices were never deleted. It inherits the chart defaults
  (`delete_indices`, older than 7 days), the same as the other prefixes.
- `curator.logs` is a list, so an environment that overrides the list does not inherit the new entry.
- The first Curator run after the upgrade deletes the whole backlog for that prefix.

### Dependency updates

Chart values need no change for any of these: the new upstream versions only add keys, and the chart renders with the
existing values. The points below are changes of behavior.

- **CloudNativePG** chart `0.30.0`, operator `1.31.0`. The `crds-installer` Job installs the CRDs of the new chart.
  - Upgrading the operator triggers a **one-time rolling update of every PostgreSQL cluster**: the liveness probe now has
    its own short termination grace period, and instance Pods no longer mount the ServiceAccount token automatically
    (containers that need the API get it through a projected volume). Plan the upgrade accordingly.
  - On **new** clusters and new databases, `CONNECT` is revoked from `PUBLIC`: an application role must own the database
    or be granted `CONNECT` (for example through `Database.spec.permissions`). Existing databases are not changed.
  - `.spec.smartShutdownTimeout` now defaults to `0` (was `180`) on new clusters; existing clusters keep their value.
  - `.spec.minSyncReplicas`, `.spec.maxSyncReplicas` and `.spec.postgresql.syncReplicaElectionConstraint` are deprecated
    (removal in 1.33) in favor of `.spec.postgresql.synchronous`, and so are the `min` / `max` values of
    `cnpg_collector_sync_replicas`. The CNPG dashboards use `observed` / `expected` only.
  - New instances are bootstrapped by an init container instead of a Job.
  - The operator ClusterRole gains `patch` on `pods/resize`.
- **Loki** chart `22.3.0` (from `18.13.7`), app `3.7.11`.
  - Chart 19: annotations and labels of `loki.serviceAnnotations` no longer apply to the headless Services. The
    `loki-{read,write,backend}-headless` Services lose their `prometheus.io/*` annotations, so Prometheus no longer scrapes
    those pods twice.
  - Chart 20: the MinIO subchart is removed (not used here), and the values schema rejects unknown top-level keys under
    `loki`.
  - Chart 22: the gateway no longer routes Loki's operational endpoints (`/flush`, `/ingester/*`, `/ring`,
    `/distributor/ring`, `/memberlist`, `/config`, ...); reach them with `kubectl port-forward` to a Loki pod. `/ui` is
    routed as `/ui/` only. The Grafana data source (`http://loki-gateway`) is not affected.
  - Gateway images: `docker.io/nginxinc/nginx-unprivileged:1.31-alpine` becomes
    `docker.io/nginx/nginx-unprivileged:1.31.11-alpine3.24`, and `ghcr.io/jkroepke/access-log-exporter` goes from `0.4.21`
    to `1.0.5`. Memcached `1.6.47`, memcached-exporter `v0.18.0`, k8s-sidecar `2.16.0`.
- **Alloy** chart `1.17.0`, app `v1.23.0`. The breaking changes of Alloy `v1.21` to `v1.23` concern `otelcol.*`, the Kafka
  components and `loki.enrich`, which the chart's configuration does not use. Config reloader `v0.94.2`.
- **Velero** chart `12.2.6`, app unchanged (`1.18.2`). The Deployment gains a `POD_NAME` environment variable.
- **Flink Kubernetes Operator** `1.16.1` (from `1.15.0`), repository
  `https://downloads.apache.org/flink/flink-kubernetes-operator-1.16.1`. Apache removes a release from `downloads.apache.org`
  once a newer one is out (1.16.0 is already gone): the dependency URL must then move to `archive.apache.org`, or
  `helm dependency build` and the `crds-installer` Job fail. The CI lint job adds the repository with the same URL.
  - The operator ConfigMap now holds a single `config.yaml` key, mounted under that name; the `flink-conf.yaml` key is
    gone. The resulting operator configuration is unchanged, except that the defaults `taskmanager.numberOfTaskSlots: 1` and
    `parallelism.default: 1` are no longer listed (they are Flink's own defaults). A manual edit of the ConfigMap now goes
    under `config.yaml`.
  - The CRDs, installed by the `crds-installer` Job, only gain fields (among them Kubernetes-native pod resource
    requirements) and stay `v1beta1`.
  - Supported Flink versions: 2.3, 2.2, 2.1, 2.0, 1.20 and 1.19 (2.3 added, none dropped).
  - The autoscaler aligns parallelism with the new `BALANCED` mode by default (was `EVENLY_SPREAD`); only jobs that
    enable the autoscaler are concerned.
  - **Operator metrics fixed**: the operator pod was annotated for a Prometheus scrape on port `9999`, but no Prometheus
    reporter was configured, so the target was down. `values.yaml` now enables the reporter
    (`kubernetes.operator.metrics.reporter.prom.*`, port `9999`) in `defaultConfiguration.config.yaml` and sets
    `metrics.port: 9999` (container port). Because that key replaces the chart's default overrides, these are copied: SLF4J
    reporter every 5 minutes, `reconcile.interval: 15 s`, `observer.progress-check.interval: 5 s`. The operator exposes
    `flink_k8soperator_*` series; no dashboard uses them yet. An environment that sets its own
    `defaultConfiguration.config.yaml` replaces this block and must keep the reporter; one that sets only
    `defaultConfiguration.flink-conf.yaml` is now ignored (`config.yaml` takes precedence) and must move it to `config.yaml`.

### CloudNativePG native backup (IDO-1252)

Everything below is off by default. It provides, in EOC, the dependencies of the high availability and native backup of
the IDO CloudNativePG clusters. Details and procedures: chart README, section *Barman Cloud Plugin (CNPG backup)*.

- **Barman Cloud Plugin** `0.16.0` (chart `cnpg/plugin-barman-cloud` `0.9.0`), `plugin-barman-cloud.enabled`. Deployed in
  the release namespace, next to the CNPG operator, which must be enabled (`cloudnative-pg.enabled`); the plugin requires
  CNPG `>= 1.30`, this chart ships `1.31.0`, and Kubernetes `>= 1.29`. Upstream images
  `ghcr.io/cloudnative-pg/plugin-barman-cloud[-sidecar]:v0.16.0` by default; the Radiant builds
  `radiantone/cgr-plugin-barman-cloud[-sidecar][-fips]:0.16` are listed, commented, in `values.yaml`. The `ObjectStore` CRD
  (`objectstores.barmancloud.cnpg.io`) is installed by the `crds-installer` Job, like the other CRDs.
- **Certificates of the plugin**, two modes:
  - **A**, cert-manager issues them (plugin default). `cert-manager.enabled` deploys cert-manager `v1.21.3`, its CRDs through
    the `crds-installer` Job. Enable cert-manager in an upgrade before the plugin; the chart refuses mode A when the
    `cert-manager.io/v1` API is missing.
  - **B**, no cert-manager: `plugin-barman-cloud.certificate.create*: false`, and the `barman-cloud-server-tls` /
    `barman-cloud-client-tls` Secrets come either from `barmanCloudTls` (PEM values, never generated, so Helm and ArgoCD
    render the same manifests) or from outside the chart. Certificate script and rotation procedure in the README.
    `x509Exporter.enabled` deploys `x509-certificate-exporter` `4.2.6`, which exposes the expiry of the two Secrets.
- **Metrics**: the plugin exposes its controller-runtime metrics on `:8080` (`--metrics-bind-address=:8080
  --metrics-secure=false`), scraped through a new annotated Service `barman-cloud-metrics`. The CNPG operator was already
  scraped through the `cnpg-operator-metrics` Service; no pod annotation is added, to avoid scraping it twice.
  cert-manager pods carry their own `prometheus.io/*` annotations; the exporter Service is annotated.
- **Dashboards** (folder `Database`, when `grafana.enabled` and `cloudnative-pg.enabled`): *CNPG - Backup & WAL archiving*,
  *CNPG - Cluster HA*, *CNPG - Operator & Barman Cloud Plugin*, under `dashboards/cnpg/`. Each has an *Active CNPG alerts*
  panel (`ALERTS{alertname=~"CNPG.*"}`): Alertmanager stays disabled, alerts are visible but nobody is notified.
- **Alerting rules**, commented out in `values.yaml` (not loaded by default): 25 CNPG rules under
  `prometheus.serverFiles."alerting_rules.yml"`, groups `cnpg-analytics-db`,
  `cnpg-observation-db` and `cnpg-plugin` (backup age and failures, WAL archiving, recovery window, instances, primary,
  replication lag, synchronous replication, data and WAL volumes, plugin certificate expiry). Generated from the same source
  as the PrometheusRule of the IDO chart (`task cnpg:alerts:eoc` in ido-helm-chart): never edit them here, regenerate.
  They match the IDO clusters in any namespace through their `<cluster>-metrics` Service. Both certificate sources are
  covered, cert-manager (mode A) and x509-certificate-exporter (mode B); the absent source never fires. Alertmanager stays
  disabled: alerts show in Prometheus and in the *Active CNPG alerts* panels. Uncomment the block (or copy it into the
  environment values file) where the IDO CloudNativePG clusters run. Every rule stays silent where those clusters do not
  run: `CNPGNoPrimary` uses no `absent()` and fires for a namespace whose
  `<cluster>-metrics` target is down, or was seen during the last 24 hours and is gone now; it resolves by itself 24 hours
  later (also after a planned uninstall of IDO from a namespace). `CNPGSyncReplicationDegraded` fires after 30 s (writes
  may block, also with `preferred` during a network partition). `CNPGPluginCertExpiringSoon` says what stops when the
  plugin certificate expires: base backups, retention and the reconciliation of the backup objects; WAL archiving goes on
  (it runs in the instance sidecar), so the backups age. Runbook links are paths in the ido-helm-chart repository
  (`/documentation/runbooks/...#anchor`).
- **Loki log alerting rule** `CNPGPoolerServerLoginFailing` (critical), off by default: `lokiRules.cnpgPooler.enabled`
  renders the ConfigMap `loki-rules-cnpg-pooler` (label `loki_rule`, rules in `loki-rules/cnpg-pooler.yaml`), loaded
  by the rules sidecar of the Loki backend. The CNPG 1.31 PgBouncer exporter has no login-failure counter, so a pooler
  that can no longer log in to PostgreSQL (`certificate verify failed` after a CA rotation, wrong password, `pg_hba`) was
  seen by no rule. The rule counts, per PgBouncer Pod (container `pgbouncer`), the lines `server login has been failing`
  or `certificate verify failed` over 2 minutes, `for: 5m`: it fires once they keep coming for about 3 minutes; the
  few seconds of cached errors of a failover do not fire it (replayed on 18 lab failovers). Severity, labels and
  annotations follow `CNPGPoolerDown`; runbook `cnpg-pooler-troubleshooting.md#p4-pgbouncer-cannot-log-in-to-postgresql`.
  The Loki ruler is not configured by default: `loki.ruler.enabled`, `loki.loki.rulerConfig` (local storage `/rules`,
  remote write of the alert series to `prometheus-server` so the alert shows in the *Active CNPG alerts* panels) and
  `loki.sidecar.rules.folderAnnotation` are commented out in `values.yaml`, and the render fails if the switch is set
  without them. Opt-in like the CNPG Prometheus rules; a value switch rather than a commented block because the rule
  file holds Prometheus template syntax (`{{ $labels.pod }}`) that the Loki chart's `extraObjects` would run through
  `tpl`, and because the chart can then check the ruler setup. Prerequisites: the Pooler Pods carry the
  `logging.radiantlogic.io/enabled: "true"` annotation (set by the IDO chart 3.4.0 when its `logging.annotations.enabled`
  is true),
  and `lokiRules.tenant` (`fake`) matches the tenant when `loki.loki.auth_enabled` is true.
- `crds-installer`: an entry can pass `set_values` to `helm template` (cert-manager renders its CRDs only with
  `crds.enabled=true`).
- CI: the lint job adds the `jetstack` and `enix` Helm repositories.

### Dashboards

- IDDM dashboards: the node memory tile no longer shows red on healthy nodes.

### Rendered difference from 2.0.3

Rendered with an existing environment values file, the manifests differ in the `grafana` Deployment, Service
and ConfigMap, the `kibana` Deployment, the `elasticsearch-master` StatefulSet, the `curator-config` ConfigMap
and the two IDDM dashboard ConfigMaps. No selector changes, no volume changes. When enabled, the CloudNativePG,
Loki, Alloy, Velero and Flink operator workloads change their images (and the objects listed in *Dependency updates*). The `crds-installer` ConfigMaps (hooks) gain
the plugin and cert-manager entries, disabled unless those components are enabled. With `cloudnative-pg.enabled`, three
dashboard ConfigMaps are added. Once the CNPG rules block is uncommented, the `prometheus-server` ConfigMap gains them
in `alerting_rules.yml` (empty otherwise). The config reloader is disabled and the pod has no checksum annotation:
Prometheus loads the rules after a restart of `prometheus-server` or a `POST /-/reload` (lifecycle API enabled).
With the default values the Loki log alerting rules render nothing; once enabled, the `loki` ConfigMap gains the `ruler`
block (its checksum restarts the `loki-backend`, `loki-read` and `loki-write` Pods), the `loki-backend` rules sidecar
gains a `FOLDER_ANNOTATION` variable, and the `loki-rules-cnpg-pooler` ConfigMap is added.

## [common-services 2.0.3] — 2026-07-24

### Scope

Version bump and Ops hardening of **common-services 2.0.3** for **Kubernetes 1.34 / 1.35** clusters:

| Domain | Components |
|---|---|
| Backup / DR | Velero |
| Databases | CloudNativePG |
| Data processing | Flink Kubernetes Operator |
| Observability / logs | Alloy, Loki |
| Removal | Nebula Operator (complete) |

Delivery via **Argo CD**: **a single final Git state** `common-services` **2.0.3**, **one sync** to that state. No intermediate Helm steps, no RC, no multi-sync migration runner.

### Version table (current → target)

| Component | Current chart | Current app | Target chart | Target app |
|---|---|---|---|---|
| Velero | `10.1.2` | `1.16.2` | `12.2.0` | `1.18.2` |
| CloudNativePG | `0.28.3` | `1.29.1` | `0.29.1` | `1.30.1` |
| Flink Kubernetes Operator | `1.14.0` | `1.14.0` | `1.15.0` | `1.15.0` |
| Alloy | `1.2.1` | `v1.10.1` | `1.13.0` | `v1.20.0` |
| Loki | `grafana/loki` `6.40.0` | `3.5.3` | `grafana-community/loki` `18.13.7` | `3.7.8` |
| Nebula Operator | `1.8.6` | — | **removed** | — |

Flink repository updated to `https://downloads.apache.org/flink/flink-kubernetes-operator-1.15.0`.

### Delivery decisions

- **A single final Git state 2.0.3**, one Argo CD sync.
- **No Helm steps / RC / multi-sync runner** for Velero or Loki.
- Velero rationale: official documentation is structured version-by-version; with the **final CRDs** applied by `crds-installer` and the target Velero image / AWS plugin, a direct 1.16 → 1.18 cut is acceptable for Ops (no need to deploy 1.17 as an intermediate step in this repository).
- Loki rationale: the Grafana Community guide describes a **`helm upgrade`** after adapting values, not a chain of twelve intermediate deployments. Local values are corrected so they are consistent with S3 + SimpleScalable before the cut.

### Why the Loki Helm repository changes

- The OSS Loki Helm chart moved to **Grafana Community**.
- On the old repository `https://grafana.github.io/helm-charts`, Loki charts **7.x+** target **GEL (Grafana Enterprise Logs)** only.
- Do **not** use `grafana/loki` `7.1.0` (or any 7.x series from the historical Grafana repository) for this OSS stack.
- Official migration link: https://grafana.com/docs/loki/latest/setup/upgrade/upgrade-to-community/
- Target: repository `https://grafana-community.github.io/helm-charts`, chart **`18.13.7`**, Loki application **`3.7.8`**.

### Breaking / Loki values

Required corrections in `charts/common-services/values.yaml`:

| Topic | Before (problematic) | After (2.0.3) |
|---|---|---|
| Repository | `grafana/loki` | `grafana-community/loki` |
| `deploymentMode` | `SimpleScalable` | **explicit** `SimpleScalable` (community default = `Monolithic`) |
| `loki.storage.type` | `filesystem` (inconsistent with S3 schema) | `s3` |
| Schema | `object_store: s3`, TSDB **v13**, period `2024-04-01` | **unchanged** (no schema rewrite) |
| Compactor | `delete_request_store: filesystem` | `delete_request_store: s3` |
| Monitoring chart 18 | `monitoring.rules.alerting` | `monitoring.alerts` (+ `monitoring.rules` without the obsolete key) |
| ServiceAccount | generated / not pinned | `serviceAccount.name: loki` (IRSA / pod identity stability) |
| Backend PVC | community default (`whenDeleted: Delete` + auto-delete) | `enableStatefulSetAutoDeletePVC: true` + `whenDeleted/whenScaled: Retain` |

S3 `bucketNames` / region remain **documented placeholders**; secrets and IRSA stay out of Git (environment overlays).

Overlays updated for the new repository / Nebula removal: `charts/common-services/override-values.yaml`, `values-qaibtest.yaml`.

### Backup Manager

- Image aligned: `radiantone/eoc-backup-manager:1.18.2`.
- Removed the legacy documentation UI configuration and associated environment variables (Huma documentation at `/docs`, `/openapi.json`, `/openapi.yaml`).
- Added `backupManager.env` (passthrough) for runtime overrides (e.g. `HTTP_READ_HEADER_TIMEOUT`).
- Ports, probes, and `LISTEN_PORT` aligned on `backupManager.service.containerPort`.

### Velero

- Chart `12.2.0` / app `1.18.2`.
- AWS plugin aligned: `velero/velero-plugin-for-aws:v1.14.4` (compatible with Velero 1.18.2).
- `upgradeCRDs: false` kept — CRDs are applied by **`crds-installer`** at the pinned final version.
- Expected runtime smoke test after sync: backup + restore.

### CloudNativePG / Flink

- CNPG chart `0.29.1` / operator `1.30.1`; CRDs via `crds-installer`; local values unchanged except for incompatibility (none required in this cut).
- Flink Operator `1.15.0` + versioned Apache URL; CRDs via `crds-installer`; webhook remains `create: false`.

### Alloy

- Chart bump `1.13.0` / app `v1.20.0` **only**.
- **DaemonSet** topology kept (`controller.type: daemonset`).
- No HA clustering / StatefulSet in this cut.

### Nebula — complete removal

Ops assumption: **no application still uses Nebula**. If CRs remain in the cluster, they are **deleted anyway** (not fail-closed).

Removed from the chart:

- `nebula-operator` dependency in `Chart.yaml`;
- `nebula-operator` values block;
- overlays (`override-values.yaml`, `values-qaibtest.yaml`);
- workaround template `templates/nebula/controller-manager-patch-rbac.yml`;
- Nebula dashboards (`dashboards/ido/graph-database.json`, `dashboards-logs/ido/nebula-*.json`);
- backup-manager RBAC specific to Nebula;
- Nebula **install** entry in `crds-installer` (no chart left to install).

**`crds-installer`** extension (no separate Job/hook):

1. config entry `action: delete` / `cleanup: true` for the `\.nebula-graph\.io` pattern;
2. list matching CRDs;
3. for each CRD, purge **all** CR instances (cluster-wide / namespaced);
4. remove blocking finalizers if needed;
5. delete the CRDs;
6. no-op if already absent;
7. does not fail because CRs existed — they are purged (`|| true` on cleanup).

Job RBAC widened with verbs on `apps.nebula-graph.io` and `autoscaling.nebula-graph.io`.

### Validation

**Git render (required before merge):**

```bash
helm dependency update charts/common-services
helm lint charts/common-services
helm template test charts/common-services --kube-version 1.34.0 >/dev/null
helm template test charts/common-services --kube-version 1.35.0 >/dev/null
```

**Runtime checklist, non-prod then prod:**

- [ ] Manifest diff limited to the five upgraded components + Nebula removal
- [ ] Velero: backup/restore smoke test after sync
- [ ] Loki: push + query historical S3 logs + new writes; no prolonged mixed-version window
- [ ] CNPG / Flink: operator Ready, existing CRs functionally unchanged
- [ ] Alloy: pods Ready, logs to Loki gateway, Prometheus scrapes
- [ ] Nebula: operator absent, CRs absent, CRDs absent, sync Healthy

### Official links

- Velero upgrade 1.17 : https://velero.io/docs/v1.17/upgrade-to-1.17/
- Velero upgrade 1.18 : https://velero.io/docs/v1.18/upgrade-to-1.18/
- Velero plugin AWS (compat) : https://github.com/vmware-tanzu/velero-plugin-for-aws
- Loki → Grafana Community : https://grafana.com/docs/loki/latest/setup/upgrade/upgrade-to-community/
- Loki community charts : https://grafana-community.github.io/helm-charts
- CloudNativePG charts : https://cloudnative-pg.github.io/charts
- Flink Kubernetes Operator 1.15.0 : https://downloads.apache.org/flink/flink-kubernetes-operator-1.15.0
- Alloy chart : https://github.com/grafana/alloy/tree/main/operations/helm/charts/alloy

### Out of scope (intentional)

- Velero 1.17 / Loki 6.55 intermediate steps and associated scripts/RCs
- Alloy topology redesign (HA clustering)
- Moving Loki off `SimpleScalable` (to be planned before Loki 4.0, not in this cut)
- `velero-ui` bump unless blocked by the new Velero (not observed as blocking here)

---

This file is the **Ops source of truth** for the common-services 2.0.3 upgrade.
