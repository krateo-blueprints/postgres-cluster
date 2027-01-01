# postgres-cluster
Created by Krateo

## The database's ServiceAccount

The ServiceAccount of the database can be named (the `Cluster`'s `spec.serviceAccountName`). The only name is the database's own,
`<release name>-cluster`. Choose with `serviceAccount`:

| `serviceAccount` | For | What the chart does |
|---|---|---|
| `operator` (default) | any database | nothing: the CloudNativePG operator looks after the account |
| `existing` | a database that exists already; a new one would wait, because the account isn't there | names the account in the `Cluster` |
| `create` | any database | names it and makes it. On a database that exists already, Krateo takes over its account and the database keeps running; plain Helm refuses |

**What stays after deletion:** the account of a database that was ordered with `create`, also when you change to another choice later. An account
that `create` took over from an existing database is deleted with that database. Delete it by hand when no database
uses it: `kubectl -n <namespace> delete serviceaccount <release name>-cluster`.

**Image pull secrets:** with `existing` and `create` the operator adds none to the account. If the database's image needs one, put it on the
account.

## PostgreSQL version

With `imageName` empty, a new database gets PostgreSQL 18 (`ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie`). A database that exists keeps the image it has. The image is a minimal one:
it has no extensions such as PGAudit. If your settings need one, name an image that has it in `imageName`.

**Before you go back to 0.1.0,** enter the image your database runs now in `imageName`:
`kubectl -n <namespace> get clusters.postgresql.cnpg.io <release name>-cluster -o jsonpath='{.spec.imageName}'`. 0.1.0 names no image by itself, so
the operator would put in its own default, which can be a newer major version. PostgreSQL can't go back from that.
