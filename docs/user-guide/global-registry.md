# Global Data Registry

A global registry project is an ordinary OpenShift project enrolled in the existing Data Registry. Enroll one or more projects to give teams a shared place to publish and discover data asset metadata across an organization. Each project keeps its own name, API path, and access controls while using the shared Data Registry backend.

The registry stores metadata and optional connection references. It does not copy the underlying data or grant access to a referenced connection, its credentials, or the data itself. See [concepts and terminology](concepts-terminologies.md) for the distinction between an asset and its physical data.

## Default access in a global project

Each global project uses the groups configured under **Settings > User
management**: **Red Hat OpenShift AI administrator groups** (RHOAI Admins) and
**Red Hat OpenShift AI user groups** (RHOAI Users).

### RHOAI Admins

Members can discover the project and create, update, delete, and view registry
collections and assets.

### RHOAI Users

Members can discover the project and view its collections and asset metadata.
They can manage assets only if they also have Data Registry admin access.

For this guide, a **Data Registry admin** is a person who can manage registry
assets. RHOAI Admins have this access by default. An organization can also grant
it to members of a custom identity-provider group without making them RHOAI
Admins.

> **Before publishing assets:** RHOAI Admins and RHOAI Users can read catalog
> metadata, including asset names, descriptions, schemas, labels, and locations.
> If the RHOAI user groups include `system:authenticated`, every authenticated
> cluster user can read this information. Check group membership under
> **Settings > User management** before publishing metadata.

## Designate a global project

These steps require a Red Hat OpenShift AI release that supports global registry
projects. You need a running Data Registry, an existing project for the shared
catalog, and permission to label it. Choose a project intended for shared asset
metadata. Set the global registry label value to `true`.

You can enroll multiple projects at the same time by labeling each Namespace.
Each labeled project is enrolled independently, uses the same backend, and has
its own project-scoped catalog access.
Removing a label removes only the grants created for that project; it does not
delete its catalog data or change grants in other enrolled projects.

```shell
# Check whether a project already has the global registry label.
oc get namespaces -l opendatahub.io/global-data-registry-project

# Set this to the project name.
PROJECT="global-ai-assets"

# Designate the project for the global registry.
oc label namespace "$PROJECT" \
  "opendatahub.io/global-data-registry-project=true"
```

## Verify access

First, confirm that the project has the expected label:

```shell
oc get namespace "$PROJECT" --show-labels
```

Then ask an RHOAI User to read an existing asset in the project's catalog. Ask
a Data Registry admin to confirm that they can add or update an asset. If
either check fails, confirm the label and group membership under **Settings >
User management**.

Before removing the global designation, ask a user who currently has catalog
access to read an existing asset in the project. Then remove the label. This
does not delete the project's assets:

```shell
oc label namespace "$PROJECT" \
  opendatahub.io/global-data-registry-project-
```

Ask the same user to read the same asset again. If the read still succeeds,
inspect and address the user's remaining project grants.

## Adapt access to your organization

Data Registry admin access lets a group manage assets and assign connections,
but it does not give the group access to connections by default. To let a custom
group select a Secret-backed connection when editing an asset, grant the group
the permission below. This lets members select a connection without changing
its settings or Secret. DCH connections use a separate access path.

### Grant a custom group Data Registry admin access

Use an existing identity-provider group from your organization. For example,
`data-curators` could be a custom group for people who manage registry assets;
it is not a built-in OpenShift or Red Hat OpenShift AI group. Bind the group to
the Data Registry admin role to let its members manage assets. This does not
make them RHOAI Admins. The second binding lets members find the project in the
Dashboard selector.

```shell
# Set these to your project and an existing identity-provider group.
PROJECT="global-ai-assets"
GROUP="data-curators"

# Allow the group to manage registry assets.
oc create rolebinding global-registry-data-admins \
  --clusterrole=feast-data-registry-admin \
  --group="$GROUP" \
  --namespace="$PROJECT"

# Allow the group to find the project in the Dashboard selector.
oc create rolebinding global-registry-data-admins-discovery \
  --role=data-registry-project-discovery \
  --group="$GROUP" \
  --namespace="$PROJECT"
```

These RoleBindings remain if you remove or move the global registry label.
Remove them separately if the group no longer needs access.

### Select a connection for an asset

A Data Registry admin can change the connection reference attached to an
asset, but this access does not make Secret-backed connections selectable. To
let the same custom group select one, apply the Role and RoleBinding below.
Listing Secrets exposes every Secret's contents in the project, including
unrelated credentials, so grant this access only if group members may read them.

Replace `global-ai-assets` and `data-curators` with your project and custom
identity-provider group. The Role lets the Dashboard list Secret-backed
connections; the RoleBinding grants that permission to the group.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: global-registry-connection-selector
  namespace: global-ai-assets
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: global-registry-connection-selector-group
  namespace: global-ai-assets
subjects:
- kind: Group
  apiGroup: rbac.authorization.k8s.io
  name: data-curators
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: global-registry-connection-selector
```

Save the manifest as `global-registry-connection-selector.yaml` and apply it to the cluster:

```shell
oc apply -f global-registry-connection-selector.yaml
```

### Use Data Connect Hub for shared connections

If Data Connect Hub (DCH) is enabled on your cluster, configure a shared
connection there and grant access through its tenant permissions. People with
access can use the DCH connection without direct access to its credential
Secret. You do not need to grant `list` access to Secrets for this purpose.

Configure DCH access separately from the Data Registry. Seeing an asset in the
registry does not grant access to its DCH connection or the underlying data.
For setup details, see the [DCH Global Tenant guide](https://github.com/opendatahub-io/data-connect-hub/blob/main/docs/user-guide/global-tenant.md).

For general access checks, see [authentication and authorization](auth.md).
