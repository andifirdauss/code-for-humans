# Library setup and review

Find the installed package version and its license. Compare two existing uses in the project, then check the documentation for that version. Keep credentials in configuration, out of examples and logs.

## Message brokers

- Give each message one handler with a name that describes the business action.
- Trace what happens if the order is saved but publishing fails. If the message must not be lost, consider saving it alongside the order in an outbox.
- Check what happens if the same message arrives twice. For example, receiving the same payment confirmation twice must not credit the account twice.

## SignalR

- Keep one hub per feature area. Identify who may receive each notification before choosing its audience.
- For a private order update, verify access on the server and send only the fields the authorized user or group needs. Never broadcast private details to all clients.

## Background jobs

- Name the job after its task. Make the schedule and time zone clear for recurring work.
- Decide what happens if a run overlaps the previous run or stops halfway. Before retrying, check whether repeating completed work could cause harm, such as sending a second invoice.

## Logging

- Record the failed action and a safe identifier that lets someone trace it. Avoid logging entire requests, customer records, tokens, or connection strings.
- Log a failure once, where the code has enough context to explain it. Do not catch an exception just to log it again.

## Dapper

- Confirm the database dialect. List the columns the caller needs and match their names to the destination fields.
- Pass values as parameters. If users choose a sort column, map their choices to a fixed list of allowed column names rather than inserting their text into SQL.
- Decide whether zero, one, or several rows are valid. Handle a missing order differently from duplicate rows when the order ID should be unique.
