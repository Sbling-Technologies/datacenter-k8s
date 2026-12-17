# PostgreSQL runbook

`PostgreSQL` (`platform/kro/rgds/postgresql.yaml`) wraps a CNPG `Cluster`
named `<name>-g<generation>`. Apps connect only through the stable services
`<name>-rw`, `<name>-ro` and `<name>-r`, which follow the current generation:
never use the generation-specific `<name>-gN-*` services or secrets. Backups of
generation N are archived under the barman serverName `<name>-gN` of the
`<name>-backup` ObjectStore.

Bumping `generation` creates a new Cluster recovered from the backups of the
previous one. kro releases the previous Cluster instead of deleting it
(`kro.run/deletion-policy: Orphaned`, needs the kro `DeletionPolicy` feature
gate): it keeps running, unmanaged, as a fallback, and must be deleted by hand.
The same happens to the current Cluster when the `PostgreSQL` is deleted.

## Restore

Needs `spec.backup.objectStore` (created even with `backup.enabled: false`)
holding a base backup of the current generation, and database, owner and
secret set in `spec.bootstrap.initdb` or `spec.bootstrap.pg_basebackup`.

1. Optionally scale the app to 0, so nothing writes to the old generation after
   its last archived WAL.
2. One commit bumping `generation` from N to N+1. For a point-in-time recovery
   also set `restore.targetTime` (RFC 3339, e.g. `2026-12-17T10:00:00Z`),
   otherwise the whole archive is replayed.
3. Wait for `kubectl -n <ns> get postgresql <name>` to show `ACTIVE`. The
   stable services keep pointing at generation N until N+1 is ready.
4. Verify the data through `<name>-rw`, then scale the app back up.
5. Once the fallback is no longer needed, delete it:

   ```sh
   kubectl -n <ns> delete cluster <name>-g<N>
   ```

   and delete the `<name>-g<N>/` prefix from the bucket (`destinationPath`),
   once generation N+1 has its own base backup.

`restore.targetTime` is only read when a Cluster is created: it has no effect
on the running generation and can be cleared in a later commit. The archive
must hold a transaction committed after it, otherwise the recovery job fails
with `recovery ended before configured recovery target was reached` (WAL is
archived at least hourly, `archive_timeout`) and retries.

## Migrating a plain CNPG Cluster

Moves `<app>-db` (a `postgresql.cnpg.io/v1` Cluster in git) to a `PostgreSQL`
named `<app>-postgres` with a `pg_basebackup` of it. Both must run the same
Postgres major version. `applications/wallabag` was migrated this way.

### PR 1: copy the data

Scale the app to 0 (`replicas: 0`), so the copy is consistent, and add the
`PostgreSQL` at `generation: 0`:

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

If `<app>-db` has a CiliumNetworkPolicy with ingress rules, allow the new pods
in (the `PostgreSQL` policy already allows the egress):

```yaml
- fromEndpoints:
    - matchLabels:
        db.lbevi.com/postgresql: <app>-postgres
  toPorts:
    - ports:
        - port: "5432"
          protocol: TCP
```

Wait for `<app>-postgres` to be `ACTIVE`.

### PR 2: switch the app

Point the app at `<app>-postgres-rw` and the `<app>-postgres-user` secret, and
scale it back up.

### Cleanup

Remove `<app>-db` (Cluster, its ExternalSecret and policies), the
`externalClusters` entry and the ingress rule above from git. Argo does not
prune the Cluster (`Prune=false,Delete=false`), so delete it by hand:

```sh
kubectl -n <ns> delete cluster <app>-db
```

Keep `bootstrap.pg_basebackup`: it is only read at creation, and a restore
takes database, owner and secret from it.
