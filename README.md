# RHOAI Data Registry

This repository contains documentation for the RHOAI Data Registry API. It is intended for RHOAI users and applications that need to register, discover, or manage data asset metadata through the API. A separate administrator guide covers enabling and operating the Data Registry.

The repository contains the OpenAPI contract, a customer-facing user guide, and an administrator guide.

## Start here

- [Data Registry API user guide](docs/user-guide/README.md) — concepts, first request, asset lookup, access control, and auditing and logging.
- [Data Registry administrator guide](docs/admin-guide/README.md) — enabling, operating, and monitoring the Data Registry (for cluster administrators).
- [Rendered API reference](https://opendatahub-io.github.io/data-registry/) and [OpenAPI contract](api-contract/data-registry-api.yaml).
- [Documentation index](docs/README.md) — the documentation map and related resources.

## Current implementation

The current API implementation is part of the [Open Data Hub Feast repository](https://github.com/opendatahub-io/feast/tree/master/sdk/python/feast/api/data_catalog). This describes where the implementation lives today; the Data Registry API and its customer documentation are intended to have an identity independent of any particular implementation.

## Related customer documentation

- [Data Registry asset registration walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/blob/main/examples/data-registry/02-register-data-asset/README.md) covers the Dashboard experience. The [Dashboard package docs](https://github.com/opendatahub-io/odh-dashboard/tree/main/packages/data-registry/docs) cover implementation and development.
- [Data Registry examples in red-hat-ai-examples](https://github.com/red-hat-data-services/red-hat-ai-examples/tree/main/examples/data-registry) provide the longer step-by-step customer walkthrough.

## Documentation status

The OpenAPI specification is published in [api-contract/](api-contract/README.md). User-guide pages that still need release-specific or operational details are marked as placeholders rather than making assumptions about a deployment. Later stages may add supporting architecture documentation, with the API contract and consumer guidance remaining the primary focus.
