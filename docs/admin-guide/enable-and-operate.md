# Enable and operate the Data Registry

This page is for a cluster administrator. The Feast operator can provision a **Data Registry**
server — a shared, cross-namespace REST API for data asset discovery. It is deployed as a
dedicated two-container pod (feast-server + kube-rbac-proxy sidecar) with its own HTTPS Service,
Route, RBAC, and observability stack. To call the API, see the
[API user guide](../user-guide/README.md).

---

## Enabling the Data Registry

The Data Registry is activated by annotating a `FeatureStore` CR:

```yaml
apiVersion: feast.dev/v1
kind: FeatureStore
metadata:
  name: data-registry
  annotations:
    dataregistry.opendatahub.io/enabled: "true"
spec:
  # Required by the CRD. Ignored in data-registry mode; the Feast operator uses data_registry.
  feastProject: data_registry
```

> **Note**
>
> The example above uses the minimal configuration. `metadata.name` must be `data-registry`.
> `spec.feastProject` is ignored in this mode. All other standalone FeatureStore
> customizations (registry backend, persistence, resources, TLS, etc.) are also
> available for data-registry CRs. For instance, to use a SQL-backed registry:
>
> ```yaml
> apiVersion: feast.dev/v1
> kind: FeatureStore
> metadata:
>   name: data-registry
>   annotations:
>     dataregistry.opendatahub.io/enabled: "true"
> spec:
>   feastProject: data_registry
>   services:
>     registry:
>       local:
>         persistence:
>           store:
>             type: sql
>             secretRef:
>               name: registry-db-secret
> ```
>
> See the Feast operator documentation for the full set of `FeatureStore`
> configuration options.

The annotated FeatureStore must be named `data-registry`. Any other `metadata.name` is
rejected with `Ready=False` and `DataRegistry=False` (`DataRegistryNameRejected`). The
Feast operator does not deploy a data-registry workload for that CR, and it removes one if it
was created under an older release.

`spec.feastProject` is still required by the CRD, but **data-registry mode ignores it**.
The catalog server already uses the fixed project `data_registry`. Applying the value
from the spec would register that name as a feature store and the UI would show it
with empty counts. The Feast operator always sets `status.applied.feastProject`, `FEAST_PROJECT`,
and `feature_store.yaml` `project` to `data_registry`. `spec.feastProject` is left as written.

When the data-registry deployment is ready, the FeatureStore and DataRegistry conditions
report: `You are running in data registry mode, feastProject value will be ignored`.

Three prerequisites must be met before the annotation takes effect:

1. **Namespace name** — the FeatureStore must be in the `rhoai-data-registry` namespace. The Feast
   operator compares the exact name, and other namespaces are not supported yet.
2. **Namespace label** — the namespace must carry `dataregistry.opendatahub.io/enabled=true` or
   `opendatahub.io/data-registry=true`. feast-module-operator applies
   `dataregistry.opendatahub.io/enabled=true` to `rhoai-data-registry`, so end users do not set it.
3. **Singleton** — only one annotated FeatureStore CR is allowed cluster-wide. If a second
   CR carries the annotation, it is rejected with `DataRegistryReady=False`. The oldest CR
   (by `metadata.creationTimestamp`) wins. The CR must still be named `data-registry`.

### Annotation strictness

Only the exact string `"true"` activates data-registry mode. Values like `"True"`, `"yes"`,
or `"1"` are logged as warnings and ignored — the CR reconciles in standard Feast mode.

---

## What gets deployed

When enabled, the Feast operator creates the following resources:

| Resource | Name pattern | Scope |
|----------|-------------|-------|
| Deployment | `feast-{cr-name}-data-registry` | Namespaced |
| Service | `feast-{cr-name}-data-registry` (ports: 443→8443, 8000→8000) | Namespaced |
| ConfigMap (auth) | `feast-{cr-name}-data-registry-auth` | Namespaced |
| ConfigMap (CA bundle) | `feast-{cr-name}-data-registry-ca-bundle` | Namespaced |
| ConfigMap (client) | `feast-{cr-name}-client` | Namespaced |
| Route | `feast-{cr-name}-data-registry` (ReEncrypt) | Namespaced |
| ServiceMonitor | `feast-{cr-name}-data-registry` | Namespaced |
| ClusterRole (viewer) | `feast-data-registry-viewer` | Cluster |
| ClusterRole (admin) | `feast-data-registry-admin` | Cluster |
| ClusterRoleBinding | `feast-{cr-name}-data-registry-auth-delegator` | Cluster |

All namespaced resources are owned by the FeatureStore CR and garbage-collected on deletion.
Cluster-scoped resources (ClusterRoles, ClusterRoleBinding) are managed via a finalizer —
they are cleaned up when the CR is deleted or the annotation is removed.

To find the API URL, read the Route host:

```sh
oc get route feast-data-registry-data-registry -n rhoai-data-registry -o jsonpath='{.spec.host}'
```

---

## Two-container pod architecture

```
kube-rbac-proxy :8443 (HTTPS)  ──HTTP 127.0.0.1:6572──►  feast-server
     │                                                         │
     │ TokenReview + SAR                           SAR (/projects)
     │ on "registries" resource                   per-namespace filtering
     │                                                         │
     └─── :8000 /metrics (Prometheus, direct scrape) ──────────┘
```

- **kube-rbac-proxy** terminates TLS and enforces per-tenant authorization via
  SubjectAccessReview on `dataregistry.opendatahub.io/registries`. The SAR **namespace**
  is the Feast project (Kubernetes namespace) from `/v1/{project}/...` path capture or from
  `?project=` on legacy registry REST — not the data-registry install namespace.
- **feast-server** runs `feast serve_registry --rest-api` with `DATA_REGISTRY_ENABLED=true`.
  It performs server-side SubjectAccessReview (SAR) for the multi-tenant list paths `/projects`,
  `/api/v1/projects`, `/v1/projects`, `/search`, and `/api/v1/search`. kube-rbac-proxy skips its own
  check for these paths (its `--ignore-paths` flag) because they span multiple tenants. Catalog
  `GET /v1/{project}/search` is tenant-scoped, so it goes through the proxy's check. Iceberg `HEAD`
  is authorized as Kubernetes `get`.

### Resource limits

| Container | CPU request | CPU limit | Memory request | Memory limit |
|-----------|-------------|-----------|----------------|-------------|
| feast-server | 100m | 500m | 256Mi | 512Mi |
| kube-rbac-proxy | 50m | 100m | 128Mi | 256Mi |

---

## RBAC — aggregated ClusterRoles

The Feast operator creates two ClusterRoles with standard Kubernetes RBAC aggregation labels:

| ClusterRole | Aggregates into | Verbs |
|-------------|----------------|-------|
| `feast-data-registry-viewer` | view, edit, admin, cluster-reader | get, list, watch |
| `feast-data-registry-admin` | admin | get, list, watch, create, update, patch, delete |

These operate on pseudo-resources in the `dataregistry.opendatahub.io` API group (registries,
namespaces, tables, volumes, generic-tables). Users with the standard OpenShift `view` role
automatically gain data-registry viewer access via aggregation.
The standard OpenShift `edit` role also receives these read permissions, but
its aggregated rules no longer grant Data Registry writes directly. This does
not make a project editor an effective read-only user: `edit` can run Pods as
ServiceAccounts in the project. If one of those ServiceAccounts has Data Registry
admin access, a project editor can use its token to write. Use `view` or a
custom limited role when a read-only boundary is required, and keep Data Registry
admin ServiceAccounts out of projects editable by those users.

The `connections:use` pseudo-resource is no longer granted by the Data Registry
admin role. Access to Kubernetes Secrets or Data Connect Hub data remains governed
by their separate permissions.

To grant a user or group access, see
[Authentication and authorization](../user-guide/auth.md).

---

## TLS architecture

```
Client ──TLS (router cert)──► OCP Router ──TLS (service-ca)──► kube-rbac-proxy ──HTTP──► feast-server
```

TLS between the Router and the proxy is auto-provisioned via OpenShift's `serving-cert-secret-name`
annotation. No manual certificate management is required.

---

## Observability

The Data Registry exposes request metrics at `/metrics` on port `8000`. This section covers what
an administrator sets up and checks. For the metric definitions, labels, and example queries, see
[Metrics and monitoring](metrics.md). For the log format, how to query the logs, and the log
level, see [Logging](logging.md).

- The feast-server starts a Prometheus metrics endpoint on **`:8000/metrics`** when
  `DATA_REGISTRY_ENABLED=true` (automatic in Data Registry mode).
- The Feast operator exposes port `8000` on the Service (named `metrics`) so Prometheus can scrape
  directly — **no bearer token required** (metrics bypass kube-rbac-proxy).
- When the `ServiceMonitor` CRD is available, the Feast operator creates a **ServiceMonitor** in the
  FeatureStore namespace. It selects the Data Registry Service and scrapes `/metrics` on the
  named `metrics` port. The ServiceMonitor carries
  `monitoring.opendatahub.io/scrape: "true"` so an installed RHOAI monitoring stack can select it.
- `/metrics` exports only the `data_registry_http_*` metrics. The Feast feature-server metrics
  (`feast_feature_server_*`, CPU and memory) are not exported in Data Registry mode. For what the
  metrics do and do not count, see [Metrics and monitoring](metrics.md#what-is-not-counted).

The `/metrics` endpoint is unauthenticated plain HTTP and bypasses kube-rbac-proxy. The Feast
operator's Data Registry NetworkPolicy allows port `8000` from:

- namespaces labelled `network.openshift.io/policy-group=monitoring` (OpenShift's own monitoring);
  and
- the OpenTelemetry collector pods that odh-observability deploys. They
  are matched by their pod labels (`app.kubernetes.io/component=opentelemetry-collector`,
  `app.kubernetes.io/managed-by=opentelemetry-operator`, and
  `app.kubernetes.io/part-of=opentelemetry`) in namespaces labelled
  `opendatahub.io/generated-namespace=true`, or `opendatahub.io/application-namespace=true` for a
  pre-created applications namespace.

A pod needs both the namespace label and the pod labels. The rule does not match the monitoring
namespace by name, so it works whatever name the `DSCInitialization` sets in
`spec.monitoring.namespace`. You do not add these labels: opendatahub-operator labels its
namespaces, and the OpenTelemetry operator labels the collector pod. Any pod that carries these
labels in such a namespace can connect to port `8000`, so restrict who can create pods there.

When RHOAI Monitoring is enabled, its Target Allocator selects ServiceMonitor objects carrying
the `monitoring.opendatahub.io/scrape: "true"` label and the OTel Collector scrapes them. The
series are stored in the Data Science Prometheus, alongside other RHOAI metrics. See
[Metrics and monitoring](metrics.md) for querying the Data Registry metrics.
For how the monitoring stack discovers and scrapes workloads, see the
[odh-observability architecture](https://github.com/opendatahub-io/odh-observability/blob/main/docs/ARCHITECTURE.md).

RHOAI Monitoring can be empty after a RHOAI install: the `Monitoring` resource reports as available
while the monitoring namespace has no collector or Prometheus pods. For the Data Registry metrics
to be collected, a cluster administrator needs to:

- install the **Cluster Observability Operator**, which provides the metrics storage and the Thanos
  querier;
- install the **Red Hat build of OpenTelemetry** operator, which provides the OpenTelemetry
  Collector and the Target Allocator;
- make sure cert-manager is installed, which odh-observability lists as a requirement for the
  Target Allocator's mTLS; and
- on the `DSCInitialization` (`default-dsci`), set `spec.monitoring.managementState` to `Managed`
  and configure `spec.monitoring.metrics.storage` with a size and a retention period.

Until these steps are done the endpoint still works, but nothing collects the series. See the
[odh-observability README](https://github.com/opendatahub-io/odh-observability/blob/main/README.md)
for the operator's prerequisites.

### Verify the endpoint and scrape

Check that the Data Registry ServiceMonitor has the expected label, endpoint, and Service selector:

```sh
oc get servicemonitor feast-data-registry-data-registry -n rhoai-data-registry -o yaml
```

Make an authenticated read request to the Data Registry API using a client with access. Start the
port-forward in one terminal:

```sh
oc port-forward -n rhoai-data-registry svc/feast-data-registry-data-registry 18000:8000
```

In another terminal, read the metrics endpoint:

```sh
curl -fsS http://localhost:18000/metrics | grep '^data_registry_http_'
```

Port-forwarding verifies the endpoint only. To verify discovery and in-cluster scraping, check
that the ServiceMonitor carries the `monitoring.opendatahub.io/scrape: "true"` label and that the
`up` series for the Data Registry job is `1` in the RHOAI monitoring stack.

---

## Mode transition — important warnings

> **Warning**
>
> **Enabling data-registry mode on the `data-registry` FeatureStore CR cleans up standard-mode
> resources** (Deployment, Services, HPAs) to avoid orphaned objects. This is by design — the
> data-registry CR runs a different workload. A FeatureStore with any other name is rejected
> and its existing workload is left in place.
>
> Before annotating an existing CR:
> - **Back up any data** in online/offline stores if needed — the PVCs are preserved (the PVC
>   safety guard blocks the transition if the CR owns existing PVCs).
> - Ensure downstream consumers (notebooks, pipelines) are updated to point to a different
>   FeatureStore CR for their feature retrieval needs.
> - The recommended approach is to use a **dedicated FeatureStore CR in the `rhoai-data-registry`
>   namespace** rather than converting an existing feature store CR.

---

## Disabling the Data Registry

Remove the annotation (or set it to any value other than `"true"`):

```sh
oc annotate featurestore data-registry dataregistry.opendatahub.io/enabled- -n <namespace>
```

The Feast operator cleans up all data-registry resources (Deployment, Service, ConfigMaps, Route,
ClusterRoles, ClusterRoleBinding, ServiceMonitor) and removes the finalizer.

---

## See also

- [Authentication and authorization](../user-guide/auth.md) — grant a user or group access
  to a project's registry.
- [Share registry access](../user-guide/sharing.md) — common sharing goals and their limits.
- [Metrics and monitoring](metrics.md) — metric definitions and queries.
