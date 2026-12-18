# Logging

The Data Registry writes structured JSON logs. Use this guide to read those lines, find them in the cluster's log store, and choose how verbose the Data Registry is.

The Data Registry does not store or ship logs. The cluster's log collector and log store do. Their configuration, access, and retention belong to the cluster administrator.

For metrics, see [Metrics and monitoring](metrics.md).

## Log format

Every line the Data Registry writes is a single JSON object. There are two shapes: request logs, one for each HTTP request, and application and server logs, written by Feast and the web server (Uvicorn).

### Request logs

```json
{"timestamp":"2026-12-17T11:38:41.157Z","severity":"WARNING","event":"http_request","service":"feast-data-registry","method":"GET","request_path":"/api/v1/v1/sales-team/namespaces/archive","status":404,"duration_ms":1.276,"request_id":"log-test-2"}
```

| Field | Meaning |
|---|---|
| `timestamp` | When the request completed. UTC, ISO 8601, millisecond precision. |
| `severity` | `INFO` for status below 400, `WARNING` for 4xx, `ERROR` for 5xx. It always follows the status code. |
| `event` | Always `http_request`. It separates request logs from audit events, which use `event_type`. |
| `service` | Service name. `feast-data-registry` unless `OTEL_SERVICE_NAME` is set. |
| `method` | HTTP method. |
| `request_path` | The path of the request, without the query string, such as `/api/v1/v1/sales-team/search`. It includes the project, collection, and asset names. |
| `status` | HTTP status code. |
| `duration_ms` | Time to handle the request, in milliseconds. |
| `request_id` | The request's `X-Request-ID` header if it matches `[A-Za-z0-9][A-Za-z0-9._-]{0,127}`, otherwise a generated 32-character ID. |
| `trace_id`, `span_id` | Present only when an OpenTelemetry span is active for the request. |

Request logs never contain request or response bodies, query strings, credentials or tokens, or the identity of the caller. Health probe requests (`/healthz`) are not logged.

### Application and server logs

```json
{"timestamp":"2026-12-18T11:06:28.515Z","severity":"INFO","service":"feast-data-registry","logger":"uvicorn.error","message":"Uvicorn running on http://127.0.0.1:6592 (Press CTRL+C to quit)"}
```

| Field | Meaning |
|---|---|
| `timestamp`, `severity`, `service` | As for request logs. `severity` is the Python log level: `DEBUG`, `INFO`, `WARNING`, `ERROR`, or `CRITICAL`. |
| `logger` | The logger that wrote the line, such as `uvicorn.error` or `feast.permissions.server.utils`. |
| `message` | The log message. |
| `exception` | The traceback, present only when the line reports an error. |

Request logs have an `event` field and no `logger`. These lines have `logger` and no `event`, which tells them apart. A few lines written before logging starts, such as Python startup warnings, are plain text.

## Queries

The queries on this page assume OpenShift Logging forwarding to a LokiStack, with a log collector that collects application logs from the `rhoai-data-registry` namespace. Namespace names, container names, and the log store depend on your installation; adjust the queries to match it.

OpenShift wraps each container log line in an envelope and puts the original line in a `message` field. Parse twice: the first `json` reads the envelope, `line_format` replaces the line with `message`, and the second `json` reads the Data Registry fields.

In the console, open **Observe > Logs**, choose the **Application** log type, and use **Show Query**.

### Request logs

All request logs:

```logql
{kubernetes_namespace_name="rhoai-data-registry", kubernetes_container_name="data-registry-server"}
| json | line_format `{{.message}}` | json | event="http_request"
```

> **Placeholder:** a screenshot of **Observe > Logs** showing this query and its results, to be added from a cluster.

Failures only:

```logql
{kubernetes_namespace_name="rhoai-data-registry", kubernetes_container_name="data-registry-server"}
| json | line_format `{{.message}}` | json | event="http_request" | status >= 400
```

### Application and server logs

> **Placeholder:** the query for application and server logs, to be added and tested on a cluster.

### Severity filters

OpenShift adds its own `level` field to the envelope. Request logs use `severity` so the two do not collide. Filter on `severity` after the second `json`.

You can add a filter on any field after the second `json`, such as `severity="WARNING"`, `request_path="/api/v1/v1/sales-team/search"`, `duration_ms > 100`, or `request_id="..."`.

Lines can take up to a minute to appear after a request while the collector batches.

## Error responses

Every response from the Data Registry includes an `X-Request-ID` header, with the same value as the `request_id` in that request's log line. When a user reports a failed request, ask for this value and find the request with a filter such as `request_id="<value>"`. If the request carries a valid `X-Request-ID` header of its own, the Data Registry returns that value.

## Set the log level

To change the log level, set the `DATA_REGISTRY_LOG_LEVEL` environment variable on the Data Registry server container. Add it to the `env` list of the `data-registry` `FeatureStore`, for example:

```yaml
spec:
  services:
    registry:
      local:
        server:
          env:
            - name: DATA_REGISTRY_LOG_LEVEL
              value: WARNING
```

| | |
|---|---|
| Accepted values | `DEBUG`, `INFO`, `WARNING` (or `WARN`), `ERROR`. Case-insensitive. |
| Default | `INFO` for request logs. Application and server logs follow the `FeatureStore` `logLevel` until this variable is set. |
| Invalid value | A warning is logged at startup and `INFO` is used. |
| Takes effect | When the pod starts. Changing the value restarts the pod. |

When set, the variable controls two things:

- the verbosity of the Feast and Uvicorn application and server logs, overriding the `FeatureStore` `logLevel` for the Data Registry pod only; and
- which request logs are written. A request log is written only when its `severity` is at or above the level. `WARNING` hides successful requests. `ERROR` keeps only 5xx responses. `INFO` and `DEBUG` write all of them.
