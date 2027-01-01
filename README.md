# postgres-cluster
Created by Krateo

## The database's ServiceAccount

The ServiceAccount of the database can be named, with `serviceAccount.name` (the `Cluster`'s `spec.serviceAccountName`). It is off by
default: the CloudNativePG operator then makes an account with the database's own name, `<release name>-cluster`.

**The name is final.** It can't be changed later; the operator refuses another one.

| The database | `serviceAccount.name` | `serviceAccount.create` |
|---|---|---|
| exists already | `<release name>-cluster`, the account it has; no other name | `false` |
| is new, with an account made by this chart | a name other than `<release name>-cluster` | `true` |
| is new, with an account you made before | that account's name | `false` |

**An account made with `serviceAccount.create` stays** after the order is deleted, and when `create` is turned off. Delete it by hand when no database
uses it: `kubectl -n <namespace> delete serviceaccount <name>`. A new order can't make an account of that name again while it is there; with
`create: false` it can use it.

The name is lowercase letters, digits and hyphens, at most 253 characters. CloudNativePG accepts no dots.

About an account the operator did not make, from CloudNativePG 1.31.0
([security](https://github.com/cloudnative-pg/cloudnative-pg/blob/v1.31.0/docs/src/security.md#using-a-shared-serviceaccount),
[source](https://github.com/cloudnative-pg/cloudnative-pg/blob/v1.31.0/internal/controller/cluster_create.go)):

- the operator only checks that it exists, and does not change it. Without it the database waits.
- the operator makes the database's `Role` and `RoleBinding` for that account itself. It does not move an existing binding to another account.
- the operator adds no image pull secrets to it. If the database's image needs one, put it on the account.

## PostgreSQL version

With `imageName` empty, a new database gets PostgreSQL 18 (`ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie`). A database that exists keeps the image it has. The image is a minimal one:
it has no extensions such as PGAudit. If your settings need one, name an image that has it in `imageName`.
