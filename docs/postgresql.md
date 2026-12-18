# PostgreSQL runbook

A `PostgreSQL` resource (defined in `platform/kro/rgds/postgresql.yaml`) runs
a CNPG `Cluster` called `<name>-g<generation>`. Apps should always connect
through the stable services `<name>-rw`, `<name>-ro` and `<name>-r`. These
follow whichever generation is current, so never point an app at the
`<name>-gN-*` services or secrets directly.

Each generation archives its backups in the `<name>-backup` ObjectStore, under
its own barman serverName `<name>-gN`.

When you bump `generation`, a new Cluster is created and restored from the
previous generation's backups. kro doesn't prune the old Cluster: thanks to
the `kro.run/deletion-policy: Orphaned` annotation (which needs kro's
`DeletionPolicy` feature gate) it orphans it instead. The old Cluster keeps
running, unmanaged, as a fallback until you delete it yourself. Deleting the
`PostgreSQL` resource works the same way and orphans the current Cluster.

## Restoring a database

Before you start, make sure that:

- `spec.backup.objectStore` is set and holds a base backup of the current
  generation. The ObjectStore is created even when `backup.enabled` is false.
- `spec.bootstrap.initdb` or `spec.bootstrap.pg_basebackup` sets the database,
  owner and secret. The restored Cluster reads them from there.

Then:

1. If you can, scale the app down to 0. Anything it writes to the old
   generation after the last archived WAL will be lost.
2. In a single commit, bump `generation` from N to N+1. To restore to a point
   in time, also set `restore.targetTime` to an RFC 3339 timestamp such as
   `2026-12-17T10:00:00Z`. Without it, the whole archive is replayed.
3. Wait until `kubectl -n <ns> get postgresql <name>` reports `ACTIVE`. Until
   then, the stable services keep pointing at generation N.
4. Check the data through `<name>-rw`, then scale the app back up.
5. When you no longer need the old generation as a fallback, delete it:

   ```sh
   kubectl -n <ns> delete cluster <name>-g<N>
   ```

   Once generation N+1 has taken its own base backup, you can also remove the
   `<name>-g<N>/` prefix from the bucket (`destinationPath`). On a bucket with
   Object Lock, this and barman's retention only hide the files: their locked
   versions stay, and are billed, until the lock expires and a lifecycle rule
   removes them.

`restore.targetTime` is only read when a Cluster is bootstrapped. It doesn't
affect the running generation, so you can clear it in a later commit.

The archive also needs at least one transaction committed after the target
time. If there isn't one yet, the recovery job fails with `recovery ended
before configured recovery target was reached` and keeps retrying. WAL is
archived at least once an hour (`archive_timeout`), so it will eventually
succeed.

## Migrating an existing CNPG Cluster

This moves an app from a plain `<app>-db` Cluster (a `postgresql.cnpg.io/v1`
resource in git) to a `PostgreSQL` resource called `<app>-postgres`, by taking
a `pg_basebackup` of the old Cluster. Both need to run the same major version
of Postgres.

### PR 1: copy the data

Scale the app down to 0 (`replicas: 0`) so the copy is consistent, and add a
`PostgreSQL` resource at `generation: 0`:

```yaml
apiVersion: db.lbevi.com/v1alpha1
kind: PostgreSQL
metadata:
  name: <app>-postgres
spec:
  generation: 0
  instances: 2
  imageName: <same image as <app>-db>
  credentialsKey: <Bitwarden prefix of the <app>-db-user ExternalSecret>
  clientSelector:
    app: <app>
  bootstrap:
    pg_basebackup:
      source: <app>-db
      database: <app>
      owner: <app>
      secret:
        name: <app>-postgres-user
  externalClusters:
    - name: <app>-db
      connectionParameters:
        host: <app>-db-rw
        user: streaming_replica
        dbname: postgres
        sslmode: verify-full
      sslKey:
        name: <app>-db-replication
        key: tls.key
      sslCert:
        name: <app>-db-replication
        key: tls.crt
      sslRootCert:
        name: <app>-db-ca
        key: ca.crt
```

If `<app>-db` has a CiliumNetworkPolicy with ingress rules, add one that lets
the new pods in. The egress side is already allowed by the `PostgreSQL`
policy.

```yaml
- fromEndpoints:
    - matchLabels:
        db.lbevi.com/postgresql: <app>-postgres
  toPorts:
    - ports:
        - port: "5432"
          protocol: TCP
```

Wait for `<app>-postgres` to become `ACTIVE`.

### PR 2: switch the app over

Point the app at `<app>-postgres-rw` and the `<app>-postgres-user` secret, then
scale it back up.

### Cleaning up

Remove from git the `<app>-db` Cluster, its ExternalSecret and policies, and
the ingress rule you added above. In `<app>-postgres`, drop the
`externalClusters` entry and replace `bootstrap.pg_basebackup` with an
`initdb` that has the same `database`, `owner` and `secret`. CNPG's webhook
rejects a `pg_basebackup` whose `source` is missing from `externalClusters`,
even on a running Cluster. Bootstrap is only read when a Cluster is created,
so the running generation isn't touched; future restores take the database,
owner and secret from `initdb`.

Argo won't prune the old Cluster because of its `Prune=false,Delete=false`
annotation, so delete it by hand, together with its leftover Backup objects:

```sh
kubectl -n <ns> delete cluster <app>-db
kubectl -n <ns> delete backup.postgresql.cnpg.io -l cnpg.io/cluster=<app>-db
```
