# postgres-cluster
Created by Krateo

## The database's ServiceAccount

The ServiceAccount of the database can be named (the `Cluster`'s `spec.serviceAccountName`). The only name is the database's own,
`<release name>-cluster`. Choose with `serviceAccount`:

| `serviceAccount` | For | What the chart does |
|---|---|---|
| `operator` (default) | any database | nothing: the CloudNativePG operator looks after the account |
| `existing` | a database that exists already; a new one would wait, because the account isn't there | names the account in the `Cluster` |
| `create` | a new database | names it and makes it. On a database that exists already Helm refuses, because the operator's account isn't Helm's |

**What stays after deletion:** an account made with `create`, also when you change to another choice. Delete it by hand when no database
uses it: `kubectl -n <namespace> delete serviceaccount <release name>-cluster`.

**Image pull secrets:** with `existing` and `create` the operator adds none to the account. If the database's image needs one, put it on the
account.

## PostgreSQL version

With `imageName` empty, a new database gets PostgreSQL 18 (`ghcr.io/cloudnative-pg/postgresql:18.7-minimal-trixie`). A database that exists keeps the image it has. The image is a minimal one:
it has no extensions such as PGAudit. If your settings need one, name an image that has it in `imageName`.
