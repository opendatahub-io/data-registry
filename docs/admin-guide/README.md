# Data Registry administrator guide

This guide is for a cluster administrator who enables and operates the RHOAI Data
Registry. To call the API, see the [API user guide](../user-guide/README.md).

Parts of this guide describe the current Feast-based implementation, such as the annotations and
the names of the resources that the Feast operator creates. These details can change as the Data
Registry evolves.

## Topics

- [Enable and operate the Data Registry](enable-and-operate.md) — enabling, what gets deployed,
  the pod architecture, RBAC roles, TLS, observability, mode transitions, and disabling.
- [Metrics and monitoring](metrics.md) — the request metrics, how to check the endpoint, and example queries.
- [Logging](logging.md) — the log format, how to query the logs, and the log level setting.
