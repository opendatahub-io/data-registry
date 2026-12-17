# Metrics and monitoring

The Data Registry exposes Prometheus metrics for HTTP requests to its REST API. Use this guide to check the `/metrics` endpoint, find the metrics, and query request rates and latency.

This page covers the Data Registry request metrics (`data_registry_http_*`), which are the metrics the `/metrics` endpoint exports.

For how metrics collection is set up, see [Observability](enable-and-operate.md#observability).

## Before you begin

You need:

- a running Data Registry deployment;
- the Data Registry namespace, `rhoai-data-registry`;
- `oc` logged in to the cluster; and
- permission to port-forward to the Data Registry Service, if you want to check the endpoint directly.

The metrics endpoint is enabled automatically when Data Registry is deployed.

## Find the metrics Service

The Data Registry Service is named `feast-data-registry-data-registry`, because its `FeatureStore` is always named `data-registry`. It exposes the Prometheus endpoint on the Service port named `metrics` (port `8000`), at `/metrics`.

```console
NAMESPACE="rhoai-data-registry"
SERVICE="feast-data-registry-data-registry"

oc get service -n "$NAMESPACE" "$SERVICE"
```

The Feast operator also creates a `ServiceMonitor` with the same name, which the cluster's monitoring stack uses to scrape this port. To check or troubleshoot it, see [Observability](enable-and-operate.md#observability) in the administrator guide.

## Check the endpoint directly

The metrics endpoint uses plain HTTP on its dedicated Service port and does not require a token. It is separate from the authenticated Data Registry API endpoint, which is served through `kube-rbac-proxy` over HTTPS.

Port-forward the Service:

```console
oc port-forward -n "$NAMESPACE" "service/$SERVICE" 18000:8000
```

In another terminal, send a normal authenticated request to the Data Registry API using the instructions in [Getting started](../user-guide/getting-started.md), then inspect the metrics exposition:

```console
curl -fsS http://127.0.0.1:18000/metrics | grep '^data_registry_http_'
```

The request counter and histogram series appear after API traffic has used the corresponding method, route, and status class. Port-forwarding checks the endpoint only; it does not show that a monitoring stack is scraping it.

## View metrics

RHOAI monitoring collects the Data Registry metrics and stores them in the Data Science Prometheus. Query them through its Thanos querier route in the monitoring namespace (`data-science-thanos-querier-route`). The route requires a `namespace=rhoai-data-registry` query parameter.

To check scrape health:

```promql
up{exported_job=~".*data-registry.*"}
```

A value of `1` means the target is being scraped. A value of `0` means Prometheus found the target but could not scrape it. No result usually means RHOAI monitoring did not discover the target. Ask a cluster administrator to check it; the steps are in [Observability](enable-and-operate.md#observability) in the administrator guide.

## Data Registry request metrics

The `route` label uses the matched FastAPI route template rather than the raw request path, so project names and other path values do not create unbounded metric series. Unmatched paths use `route="unmatched"`. HTTP methods other than the standard ones (`CONNECT`, `DELETE`, `GET`, `HEAD`, `OPTIONS`, `PATCH`, `POST`, `PUT`, `TRACE`) use `method="OTHER"`. The `status_class` label is `1xx`, `2xx`, `3xx`, `4xx`, or `5xx`.

### `data_registry_http_requests_total`

**Type:** Counter. **Labels:** `method`, `route`, `status_class`. Counts completed HTTP requests.

### `data_registry_http_request_duration_seconds`

**Type:** Histogram. **Labels:** `method`, `route`, `status_class`. Records request duration in seconds. Buckets span 5 ms to 10 s.

### `data_registry_http_requests_in_flight`

**Type:** Gauge. **Labels:** `method`. Counts requests currently being handled.

### What is not counted

- **Kubernetes health probes.** Requests to `/healthz`, which the readiness, liveness, and startup probes use, are not user traffic and are not counted.
- **Requests rejected before they reach the registry.** `kube-rbac-proxy` handles authentication and authorization. A request it rejects with `401` or `403` never reaches the Data Registry, so it is not counted.

## Example queries

```promql
# Request rate by route and response class.
sum by (route, status_class) (
  rate(data_registry_http_requests_total[5m])
)

# 95th-percentile request latency by route.
histogram_quantile(
  0.95,
  sum by (le, route) (
    rate(data_registry_http_request_duration_seconds_bucket[5m])
  )
)

# 5xx error rate by route.
sum by (route) (
  rate(data_registry_http_requests_total{status_class="5xx"}[5m])
)

# Share of requests that fail with a 5xx.
sum(rate(data_registry_http_requests_total{status_class="5xx"}[5m]))
/
sum(rate(data_registry_http_requests_total[5m]))

# Current requests being handled by method.
sum by (method) (data_registry_http_requests_in_flight)
```

For rate queries, wait for at least two successful scrapes before querying. The smallest histogram bucket is 5 ms, so faster requests are reported within the first bucket.

