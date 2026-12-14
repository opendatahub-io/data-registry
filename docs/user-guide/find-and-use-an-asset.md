# Find and use a registered asset

Use the API to find an asset's metadata, then access its data through the referenced storage system. Start with the `REGISTRY_URL` and `PROJECT` values from [Getting started](getting-started.md). The API calls a collection a `namespace`.

## Find an asset

Choose a collection from the first request's `namespaces` response. List structured assets of any supported format and unstructured volumes separately. If your first request required `--cacert`, use it here too:

```bash
COLLECTION='training-data'
printf 'Authorization: Bearer %s\n' "$(oc whoami -t)" | \
  curl --silent --show-error -H @- \
  "$REGISTRY_URL/v1/$PROJECT/namespaces/$COLLECTION/generic-tables"
printf 'Authorization: Bearer %s\n' "$(oc whoami -t)" | \
  curl --silent --show-error -H @- \
  "$REGISTRY_URL/v1/$PROJECT/namespaces/$COLLECTION/volumes"
```

Use an asset's **resource name**, rather than its display name, to retrieve its details. For a table named `sales`:

```bash
printf 'Authorization: Bearer %s\n' "$(oc whoami -t)" | \
  curl --silent --show-error --include -H @- \
  "$REGISTRY_URL/v1/$PROJECT/namespaces/$COLLECTION/generic-tables/sales"
```

For a volume, replace `generic-tables/sales` with `volumes/<volume-name>`. A `404` means the named collection or asset was not found in that project; check the resource name and asset type.

## Use the result

The response describes the asset, including its `format` and optional `storage_location` or `connection_ref`. A connection reference identifies a connection; it does not return credentials. Either reference can be absent, and a registered location does not prove that the data exists or is reachable. Obtain access to the underlying data source separately.

For response fields and registration operations, see the [API reference](https://opendatahub-io.github.io/data-registry/). For a complete workbench example that reads registry metadata and then fetches an object from storage, follow the [customer walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/blob/main/examples/data-registry/03-use-registry-api/README.md).
