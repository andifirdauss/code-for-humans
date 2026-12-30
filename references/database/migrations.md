# Migrations: keep old and new writers compatible

Inspect migration history, generated SQL, deployment order and rollback windows. Identify every writer, including imports and scheduled jobs. A direct rename may be fine during an agreed outage. During a rolling release, an old worker can still write the old column after a backfill appears complete.

Suppose `Orders.CustomerRef` must become `BuyerRef` without changing values. Check the engine's locking and transactional DDL behavior. Rehearse on a sanitized copy with representative volume and a tested recovery path.

1. Add a nullable `BuyerRef`. Keep reads on `CustomerRef` and deploy writers that update both in the same transaction.
2. Once old writers have drained, copy current values in short, restartable batches, for example 500 order IDs at a time. Repair mismatches as well as missing values: an old worker may have changed order 1001 from A7 to B9 after a newer writer copied A7. Compare and copy within the database to avoid stale client-side writes.
3. Check nulls and mismatches against the original contract. Switch reads only after reconciliation. Keep dual writes through the rollback window; reverting to an old writer requires reconciliation again.
4. Retire old reads and writes before removing the old column in a later release. Preserve required constraints and indexes.

Interrupt and resume a batch. Verify order 1001 reads B9 through both versions. Pause on excessive lock waits or replication lag; dropping the new column is not a data recovery plan.
