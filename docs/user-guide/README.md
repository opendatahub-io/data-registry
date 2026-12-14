# Data Registry API user guide

This guide is for a user of Red Hat OpenShift AI (RHOAI) who wants to call the Data Registry API directly. It assumes that you have a RHOAI/OpenShift token that the cluster accepts. Your access to a project and its registry operations is controlled by the permissions granted in that RHOAI environment.

The guide focuses on API consumers. For registering and browsing assets in the Dashboard, see the [asset registration walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/blob/main/examples/data-registry/02-register-data-asset/README.md). For the complete setup and workbench exercise, see the [Data Registry customer walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/tree/main/examples/data-registry).

For operations and schemas, see the [rendered API reference](https://opendatahub-io.github.io/data-registry/) or the [OpenAPI contract](../../api-contract/data-registry-api.yaml).

## Topics

- [Concepts and terminology](concepts-terminologies.md)
- [Getting started](getting-started.md)
- [Find and use a registered asset](find-and-use-an-asset.md)
- [Authentication and authorization](auth.md)
- [Share registry access](sharing.md)
- [Auditing and logging](auditing-and-logging.md)

The exact API URL, available operations, and access configuration can depend on the RHOAI release and cluster setup. The pages below identify details that still need release-verified guidance.
