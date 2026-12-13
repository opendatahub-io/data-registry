# Data Registry API user guide

This guide is for Red Hat OpenShift AI (RHOAI) users and administrators who want to use Data Registry assets, call its API, or share a registry project. Direct API calls require a RHOAI/OpenShift token that the cluster accepts. Your access to a project and its registry operations is controlled by the permissions granted in that RHOAI environment.

The guide focuses on API consumers. For registering and browsing assets in the dashboard, see the [Data Registry dashboard documentation](https://github.com/opendatahub-io/odh-dashboard/tree/main/packages/data-registry/docs). For a hands-on example, see the [Data Registry customer walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/tree/main/examples/data-registry).

For operations and schemas, see the [rendered API reference](https://opendatahub-io.github.io/data-registry/) or the [OpenAPI contract](../../api-contract/data-registry-api.yaml).

## Topics

- [Concepts and terminology](concepts-terminologies.md)
- [Getting started](getting-started.md)
- [Authentication and authorization](auth.md)
- [Share registry access](sharing.md)
- [Global Data Registry](global-registry.md)
- [Auditing and logging](auditing-and-logging.md)

The exact API URL, available operations, and access configuration can depend on the RHOAI release and cluster setup. The pages below identify details that still need release-verified guidance.
