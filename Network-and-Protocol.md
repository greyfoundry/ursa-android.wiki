# Network and Protocol

Uptime Kuma's real-time API is an internal Socket.IO interface; its public REST
surface covers status pages. URSA treats the socket API as unstable and isolates all
of its quirks in one adapter, so the rest of the app only ever sees clean domain
models. Current shapes were verified against digest-pinned live Kuma 2.4.0 through
2.5.13 instances, plus the explicitly tested 3.0.0-beta.4 preview.

## Two channels

- **Socket.IO** (authenticated): live state, exact bounded history, certificates,
  monitor and maintenance management, tags/groups, notification assignment, imports,
  exports, and bulk actions. One connection is active at a time; an explicit fleet
  refresh may use at most two short-lived additional clients.
- **REST** (unauthenticated): public status pages, fetched with Ktor.

Custom access headers are stored per connection and applied to Socket.IO polling,
WebSocket upgrades, authenticated requests, and exact-matching saved status-page REST
calls. Names/values are validated against injection and duplicates before connection.
Existing monitor edits always patch a newly fetched full object, so unknown fields
from newer Kuma releases stay intact. A registry declares the native boundary for
every verified 2.5.13 monitor type; unsupported, unknown, or drifted fields block a
native write and retain the Kuma browser escape. Saved secrets never leave the
network adapter as readable UI state.

## Authentication

For Kuma v2, login uses Socket.IO with username/password and an optional TOTP code.
The returned JWT is encrypted on the device and reused on reconnect.

For the verified v3 beta.4 preview, password/TOTP login uses Kuma's HTTP auth
endpoints. URSA then reconnects its live socket with the session cookie. Only that
session is encrypted in the existing connection store; passwords, codes and 2FA
challenges are never saved. Cookies stay scoped to the configured server's origin.
For example, restarting URSA restores a valid session without asking for your
password again. An expired or revoked session requires signing in again.

Beta.4 was checked with fresh and upgraded SQLite and MariaDB databases, including
MariaDB with required TLS. Other previews and future v3 releases remain unverified.
Keep production Kuma on a stable release and back up its data before an upgrade.

At login, v3 sends initial monitor statuses in a batch after the monitor list. URSA
waits for this batch before refreshing fleet summaries, avoiding false Pending rows.

## Wire quirks the adapter handles

- **Positional events.** Some events arrive as positional multi-argument emits rather
  than objects, for example average ping, uptime (a numeric period in hours and a
  0..1 fraction), and certificate info. These are read from the argument array
  directly.
- **camelCase vs snake_case.** The live `heartbeat` event is camelCase
  (`monitorID`), while `getMonitorBeats` rows are snake_case (`monitor_id`,
  `down_count`). Both are modeled.
- **Double-encoded JSON.** Some fields (such as tags and notification config) arrive
  as JSON encoded inside JSON and must be parsed twice.
- **Status codes.** Heartbeat status: 0 down, 1 up, 2 pending, 3 maintenance.
- **Version capabilities.** URSA distinguishes verified, unknown-newer, and unsupported
  server contracts. Read-only behavior can remain available while writes stay gated.

## Design

The parser is a pure function over JSON that produces domain models, kept free of
Android and Socket.IO types so it is unit-testable on the JVM. If you touch a new
endpoint or event, capture it from a live instance first, then extend the adapter and
its tests. Never scatter protocol assumptions across the app.

See also [Push Internals](Push-Internals) for the webhook payload Kuma sends to push
endpoints.
