# Delivering live updates to the right audience

Compare the acceptable delay with the current polling cost. Keep polling for occasional status checks. A live update is a doorbell: it tells someone to check the door, not what happened while they were away.

Use **server-sent events (SSE)** for one-way browser updates over HTTP. Check proxy buffering and idle timeouts. Choose a raw **WebSocket** for a required bidirectional protocol when the project already handles framing, reconnection and slow readers. Where **SignalR** is installed, keep a hub per feature and inspect its authentication and cross-replica delivery configuration.

**Example.** Dispatcher 17 watches order 1001 in tenant 7. Derive tenant and identity from the authenticated connection. Check order access before adding it to the order group; never trust a submitted group name. Publish only the order ID and revision after commit. Revoke membership on access loss. A group is a routing list, not an authorization check.

On reconnect, authorize again, subscribe, then fetch the current snapshot. Buffer updates during the fetch; discard old revisions and refetch on a gap. For slow clients, collapse superseded status updates instead of retaining an unbounded queue.

**Verify.** Disconnect at revision 8. Publish 9 and 10 from another replica. Reconnect and confirm revision 10 wins even if 9 arrives late. A tenant 8 connection must receive neither event nor snapshot.

[SignalR groups](https://learn.microsoft.com/en-us/aspnet/core/signalr/groups) · [WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API) · [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
