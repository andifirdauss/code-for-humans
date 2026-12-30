# Sending notifications without double delivery

Find the existing consent records, sender identities, templates, provider credentials and delivery callbacks. Decide whether the event warrants an interruption. Keep low-priority updates in the account history. A provider accepting a message is like a post office accepting a parcel: it hasn't necessarily reached the recipient.

- **Email:** use for detailed receipts. Honor suppression lists and stop resending to a permanent bounce.
- **SMS:** reserve for time-sensitive notices. Check consent, opt-outs, sender restrictions and the segment count of translated text.
- **WhatsApp:** check opt-in and the current service window. Outside that window, use an approved template in the recipient's language.
- **Push:** send a minimal alert, not private lock-screen details. Reauthorize the linked resource on open. Retire confirmed invalid device tokens.

**Example.** Order 1001 becomes ready at 14:00. Persist one pickup notice for customer 27 and this status transition. Before dispatch, recheck preferences and whether pickup is still pending. Use the selected channel, record its provider message ID, then verify and deduplicate status callbacks. A timeout is an unknown result: reconcile before retrying or using a separately consented fallback.

**Verify.** Replay the ready event and deliver a late queued callback after delivery. Expect one send and no status regression. Opt out before dispatch: no SMS or automatic channel switch.

[SendGrid](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event) · [Twilio SMS](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status) · [WhatsApp](https://www.twilio.com/docs/whatsapp/key-concepts) · [Firebase push](https://firebase.google.com/docs/cloud-messaging/manage-tokens)
