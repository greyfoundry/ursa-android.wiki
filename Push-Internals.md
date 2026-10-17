# Push Internals

URSA uses the UnifiedPush Android connector. The design goal is simple: receive a
Uptime Kuma Webhook payload through a distributor and render it as a notification,
with no relay server and no proprietary push service.

## Flow

```
Uptime Kuma  --Webhook (JSON)-->  distributor (ntfy, ...)  --push-->  UrsaPushService  -->  notification
```

## Receiving

Push events are handled by a `PushService` (the connector's current API). It is
declared in the manifest as **not exported**: the connector ships its own internal
receiver that forwards events to the service, so there is no exported push surface to
harden. The service handles four callbacks:

- **new endpoint** - the endpoint URL is encrypted and surfaced for managed or advanced
  manual Kuma Webhook setup.
- **message** - the payload bytes are parsed and turned into a notification.
- **registration failed** and **unregistered** - logged and reflected in state.

> The connector's older `MessagingReceiver` is deprecated; URSA uses `PushService`.

## The payload

Uptime Kuma's Webhook posts JSON shaped like `{ heartbeat, monitor, msg }`, where
`msg` is ready-made text such as `"[name] [Down] connect ECONNREFUSED ..."`. With
ntfy, appending `?up=1` to the endpoint makes it forward these raw bytes untouched.

Because Kuma sends plain JSON (not web-push-encrypted), messages arrive unencrypted.
The payload is treated as **untrusted input**: it is parsed tolerantly (a body that
is not the expected JSON yields a safe fallback rather than a crash) and is only ever
rendered into a notification, never acted upon. The parser is pure and unit-tested.

## Notifications

Notifications use stable critical, standard, silent, recovery, maintenance, and
update channels. On Android 13+ the `POST_NOTIFICATIONS` runtime permission is
required; the UI requests it, and the service drops the notification rather than
crashing if it is missing. Server scope plus monitor ID produces a collision-safe
stable notification identity.

Rendered delayed/repeating alert content is encrypted at rest. WorkManager receives
only an opaque alert ID. Recovery cancels pending work; immutable PendingIntents to
non-exported receivers implement acknowledge and one-hour snooze. Exact duplicate
transitions are suppressed for two minutes without suppressing real state changes.

## Registration UI

The Browse > Notifications screen lists distributors, requests permission, validates the
endpoint, and can create/update/test/remove a dedicated marked Webhook provider on
the active Kuma server. Only marked providers are managed. Assignment reads are
bounded and writes are serialized to avoid restarting a fleet simultaneously.

Managed payloads bind to an encrypted random server scope and monitor directory.
That binding enables collision-safe notification IDs, exact-server actions, policy
explanations, grouping, dependencies, thresholds, and a bounded encrypted lifecycle
timeline. Unknown or manual payloads stay immediate and provider-neutral rather than
being guessed into a saved server.
