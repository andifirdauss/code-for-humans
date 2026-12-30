# Transactions: reserve the last unit once

Find the transaction owner, isolation level, retry policy and every writer of inventory. Define the invariant first: with one unit of SKU 42, at most one reservation may commit. Reading the balance and then saving a calculated value lets two requests both claim success.

1. Begin one short transaction. Claim a unique request key scoped to the tenant and operation, such as `shop7/reserve/R19`. Record the requested SKU and quantity alongside it.
2. Decrement inventory only where the SKU matches and stock is at least one. Require exactly one affected row. If none qualify, roll back and report unavailable. Save the reservation and its result under the key, then commit. Roll back all changes on a pre-commit failure.
3. On a duplicate key or lost commit response, resolve the committed result from the authoritative store. Return it only for the same payload. Reject key reuse with different inputs. If the outcome remains uncertain, reconcile before retrying with that same key.

For rules spanning multiple rows, verify that isolation or explicit locking protects the entire decision. Retry a confirmed transient abort as a bounded whole transaction, never just its last statement. Keep remote calls outside the lock window.

Race R19 and R20: expect one reservation and zero stock. Replaying the winner must return its original ID. Force failure after decrement in a fresh case: stock must remain one.
