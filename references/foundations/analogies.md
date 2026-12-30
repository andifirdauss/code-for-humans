# Daily explanations with limits

Start with the rule or relationship the reader needs to understand. Pick one familiar situation outside software, map the relevant parts to the code, and test the comparison against a failure. The analogy should still describe a recognizable situation if the reader skips the technical `Example:`. A benefit statement or the same example in simpler words is not an analogy. If the comparison teaches a false guarantee, narrow or replace it. Use the developer's language and local context.

| Concept | Everyday explanation | Where the comparison stops |
| --- | --- | --- |
| Dependency injection | A cook receives ingredients instead of growing them. | Someone must still choose, supply and replace them at the right time. |
| Interface | A plug fits a standard socket. | A matching shape alone doesn't guarantee compatible voltage or behavior. |
| Repository | A librarian locates and returns a requested book. | A lookup may find nothing; borrowing can race another request. |
| Transaction | A transfer debits one account and credits another together. | A separate bank or email service may be outside that transaction. |
| Message broker | A post office routes parcels to recipients. | Acceptance at the counter doesn't prove delivery or processing. |
| Queue | Customers wait for the next available cashier. | Several cashiers can finish in a different order. |
| Publish/subscribe | Several radios tune in to one broadcast. | Whether an absent listener can catch up depends on retention. |
| Cache | Keep a copy of a frequently used price sheet on the desk. | A new official price can make the copy stale. |
| Rate limiting | A venue admits 20 visitors per minute. | Limits on arrivals do not cap everyone still inside. |
| Retry | Call again after a dropped connection. | The other person may already have placed the order. |
| Circuit breaker | A safety switch cuts power after repeated trouble. | Recovery needs a policy for when to test again. |
| Idempotency | Scanning the same paid ticket twice does not create another admission. | Repeated requests can still run and return different responses. |
| Middleware | Visitors pass a series of checkpoints before reaching an office. | A checkpoint can stop the visit or inspect the response on the way back. |
| Authentication | A receptionist checks who owns a badge. | A valid badge doesn't open every door. |
| Authorization | An access list determines who may enter the records room. | Access to one room doesn't imply access to every record. |
| Database index | A book index points to pages containing a term. | It costs space and must be updated when the content changes. |
| Logging | A shift diary records notable events. | Missing entries don't prove nothing happened. Keep private details out. |
| Background job | Staff reconcile the till after the shop closes. | Work can stop halfway and may need a safe restart. |
| Load balancing | An attendant directs shoppers to available checkouts. | Equal numbers of shoppers can still mean unequal workloads. |
| Deadlock | Two drivers each block the space the other needs to move. | Real systems may abort one participant; retry only if safe. |

**Worked lesson:** a bank receives transfer T8, debits 30 and credits 30, but the customer's connection drops before confirmation. A second call is a retry. Keeping the same transfer identity and enforcing a single financial effect makes it idempotent. Ask: what happens if the second call uses a new identity? It may be indistinguishable from a second intended transfer.
