# Authentication and authorization

The Data Registry uses an OpenShift token to identify you and OpenShift project roles to decide what you can do.
In an API path such as `/v1/team-a/namespaces/training-data`, `team-a` is the OpenShift project where access is checked.
`training-data` is a registry collection. The API calls it a `namespace`, but it is not a separate access boundary.

## Authenticate a direct API request

Sign in to the cluster hosting the registry and check your identity:

```shell
oc config current-context
oc whoami
oc whoami -t
```

Send that token to the protected endpoint supplied for your RHOAI environment:

```shell
curl -i -H 'Authorization: Bearer <token>' \
  'https://<data-registry-host>/v1/<project>/namespaces'
```

The proxy checks the token and the requested operation in the project named in the URL. A valid token alone does not
grant project access. Treat the token printed by `oc whoami -t` as a secret; do not put it in code, shared notebooks,
logs, or commits.
The [asset registration walkthrough](https://github.com/red-hat-data-services/red-hat-ai-examples/blob/main/examples/data-registry/02-register-data-asset/README.md)
covers browser use; Dashboard users do not need to paste a token into the UI.

## Understand project roles

If you have one of the standard OpenShift roles in a project, you also receive these Data Registry permissions:

| Project role | Data Registry | Other project permissions |
| --- | --- | --- |
| `view` | Read metadata in the project | Read most project resources; cannot read Secrets. |
| `edit` | Read metadata; no direct write grant | Edit most resources, including Secrets; cannot manage access. |
| `admin` | Read and manage metadata in the project | Manage most project resources and project access. |

The registry adds its read permissions to `view`, `edit`, and `admin`, and its write permissions to `admin`.
An `edit` role therefore does not directly authorize registry writes, even though it allows edits to other resources.
Roles and bindings are additive: if you have more than one, your effective access is the combination of their grants.
This table describes requests made with your own identity. An editor who can run a workload under a more privileged
ServiceAccount can also use that account's permissions.
These registry permissions apply to **all collections and assets in the project**. There is no separate per-asset or
per-collection registry grant. A role in one project does not grant access in another project.

## Use a registry-only role

If someone needs registry access without general project access, a project administrator can bind one of these roles:

| Registry role | What it grants in the project |
| --- | --- |
| `feast-data-registry-viewer` | Read registry metadata. |
| `feast-data-registry-admin` | Read and manage registry metadata. |

These roles do not grant access to Kubernetes Secrets, Data Connections, or the physical data described by an asset.
The Dashboard project selector might also need a separate project-discovery grant.
See [Share registry access](sharing.md) for common goals and their limits.

An OpenShift project administrator, or someone allowed to bind the chosen role, can grant access. RHOAI administrator
status alone does not grant permission to manage RoleBindings in the project. The registry roles must be installed.
For example, to grant `alice` registry-only read access in `team-a`:

```shell
oc adm policy add-role-to-user feast-data-registry-viewer alice \
  -n team-a --rolebinding-name=data-registry-viewer-alice
```

For a group, use `oc adm policy add-role-to-group`. A RoleBinding to either registry ClusterRole applies only in the
project where the binding is created. It cannot remove broader access that the recipient already has.

## Verify and revoke access

Have the recipient sign in with their own account and check the project and effective rules:

```shell
oc whoami
oc get projects
oc auth can-i --list -n team-a
```

Then make a real registry read or write request as appropriate. Some `oc` versions cannot reliably check the registry's
virtual RBAC resources with `oc auth can-i`. An invalid or missing token usually returns `401`; insufficient permission
in the requested project returns `403`.

To revoke the example grant, the grantor can run `oc delete rolebinding data-registry-viewer-alice -n team-a`. Check
access again after the change propagates: another binding might still grant it.
