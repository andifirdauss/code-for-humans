# Choosing how to deliver a message

Trace an existing publisher through its configured destination to the consumer's commit. If the caller needs the result now and both operations share a transaction, keep a direct call. A work queue hands one ticket to one worker; an event stream keeps a ledger different teams can reread.

- **RabbitMQ:** route work to queues. Check bindings and distinguish publisher confirmation from consumer acknowledgement.
- **Azure Service Bus:** use a managed queue for competing workers or topic subscriptions for independent recipients. Check lock duration against processing time.
- **Kafka:** use retained events for replay. Choose a partition key for ordering, such as order ID, and separate consumer groups for independent readers.
- **MassTransit:** a .NET messaging framework, not another broker. Inspect existing transport, endpoint and outbox registrations before adding another publisher.

**Example.** Shipping must learn that order 1001 was paid even if the broker is down. Commit payment and outbox event `pay-84` together. Relay the event with the same ID on retry. In the shipping handler, commit a unique consumer/event receipt and the shipment together before acknowledging, completing or advancing the partition offset. A duplicate receipt means no second shipment. Don't commit past unfinished records.

**Verify.** Stop publishing during checkout, then restart. Kill the consumer after commit but before acknowledgement. Expect one shipment despite redelivery. Bound retries for malformed messages; quarantine them with a reason and a controlled replay path.

[RabbitMQ](https://www.rabbitmq.com/docs/reliability) · [Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/message-transfers-locks-settlement) · [Kafka](https://kafka.apache.org/intro/) · [MassTransit](https://masstransit.massient.com/concepts/outbox)
