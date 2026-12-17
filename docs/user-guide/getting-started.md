# Getting started

To get started with Data Registry you can make a read-only Data Registry API request. The registry stores asset metadata; registering an asset does not upload its data.

## Before you begin

You need an OpenShift login, the project whose registry you want to read, and that project's registry read permission. You also need the HTTPS Data Registry API base URL for your RHOAI installation.

## Get the API URL

Use the URL supplied by your cluster administrator or the documentation for your installed RHOAI release. The OpenAPI contract's default server is an **in-cluster** address, not a URL that a workstation can necessarily reach. For example, the [RHOAI 3.6 workbench walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/blob/main/examples/data-registry/03-use-registry-api/README.md) uses its cluster's HTTPS Service and projected service CA. Service names, ports, and external exposure can differ by installation. A cluster administrator can read the registry's Route host as described in the [administrator guide](../admin-guide/enable-and-operate.md#what-gets-deployed).

## Make your first request

Run this from a terminal that can reach the supplied URL and has `oc` and `curl`. Replace the URL and project with values for your installation:

```bash
REGISTRY_URL='https://<data-registry-host>'
PROJECT='team-a'

oc config current-context
oc whoami
printf 'Authorization: Bearer %s\n' "$(oc whoami -t)" | \
  curl --silent --show-error --include -H @- \
  "$REGISTRY_URL/v1/$PROJECT/namespaces"
```

A successful response is `200` with a `namespaces` array of collections. A `401` usually means the token is missing or invalid; a `403` means that identity lacks permission in the project named in the URL. If the endpoint uses a private CA, add `--cacert /path/to/ca.crt` to `curl`; keep TLS verification enabled. The pipe keeps the token out of `curl`'s command-line arguments and requires curl 7.55 or later. Treat the token as a secret and do not use shell tracing or save it in scripts, shared notebooks, or logs.

## Next steps

- [Find and use a registered asset](find-and-use-an-asset.md) with the same URL and project.
- [Understand authentication and authorization](auth.md) if access fails.
- Follow the [Data Registry customer walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/tree/main/examples/data-registry) for a complete exercise.
