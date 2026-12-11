# Architecture

URSA is a thin, reactive client. A network layer parses Uptime Kuma's wire formats
into clean domain models, repositories expose those as flows, and Compose renders
them. URSA has no separate backend; explicit management actions update only the
authenticated Kuma server, and the app holds as little as possible.

## Data flow

```
Uptime Kuma  --Socket.IO-->  core.network (adapter: parse/normalize wire -> domain)
             --REST (Ktor)->        |
                                     v
                             data.repository (StateFlow<DomainModel>, single source of truth)
                                     v
                             ui.* (Compose, collectAsStateWithLifecycle)

core.storage (DataStore + Tink)  --encrypted sessions/cache-->  core.network + repositories
distributor (ntfy)  --push-->  core.push (UnifiedPush service)  -->  system notification
```

## Layers

- **core.network** - one Socket.IO connection per active server plus bounded temporary
  sockets for explicit fleet refresh, and a Ktor REST client for public status pages.
  Authentication, capabilities, full-object guarded monitor writes, maintenance,
  notification setup, import/export input, and Kuma wire quirks stay here. See
  [Network and Protocol](Network-and-Protocol).
- **core.storage** - DataStore Preferences with Tink AES-256-GCM encryption at rest;
  the master key lives in the Android Keystore. Session tokens and explicitly added
  access headers are encrypted; passwords and TOTP codes are never persisted.
- **core.push** - the UnifiedPush receive path and notification rendering, including the
  down-to-up transition tracking that reports how long a monitor was down. See
  [Push Internals](Push-Internals).
- **core.work** - WorkManager jobs and notifiers that run without the UI: the daily
  TLS-expiry reminder and the periodic slow-response check (which briefly connects to
  each saved server, reads the latest heartbeats, and alerts on monitors that are up but
  over a response-time threshold). The threshold evaluator is a pure, unit-tested object.
- **data.model** - the domain types (monitors, heartbeats, certificates, status
  pages).
- **data.repository** - `MonitorRepository` owns the active socket and mutation
  boundaries. `FleetRepository` builds the cache-first all-server Home model and limits
  an explicit refresh to at most two temporary sockets.
- **ui** - one `UrsaViewModel`; serializable non-secret Navigation 3 route keys;
  Home, Monitors, Incidents, and Browse in a Material 3 Adaptive bar or rail; and a
  canonical list-detail navigator for monitor inventory/detail. Released Settings and
  Notifications route names remain restorable even though those tools now live in
  Browse. Service favicons are fetched best-effort by `FaviconCache`.
- **benchmarks** - a non-shipping Android test module seeds deterministic encrypted
  100/500/1,000-monitor snapshots, generates the Baseline Profile, and measures
  release-like startup, frame timing, and memory.

## The `:wear` module

`shared/src/main/kotlin` contains the small cookie-session adapter compiled into
both apps. This keeps origin validation and session serialization identical without
adding a separate Gradle module or networking subsystem.

The Wear OS companion is a separate Gradle module (`:wear`) sharing the application
ID. It can poll a public status page directly for dashboard/detail/tile/complications.
The GitHub phone build can also send a confirmed private session to a same-signed watch
over the Wear Data Layer; the watch revalidates and encrypts it. The F-Droid phone
and Wear flavors omit Play Services and the pairing control. See [Wear OS](Wear-OS).

## Principles

- **Verify before you model.** Uptime Kuma's socket API is internal and unstable, so
  every wire shape URSA relies on was captured from a live instance.
- **One adapter owns the quirks.** Positional socket events, snake_case vs camelCase
  fields, and double-encoded JSON are all handled in the network layer and nowhere
  else.
- **State-driven UI.** Navigation keys carry no secrets. Reconnects keep cached or live
  content visible with explicit freshness rather than bouncing to the login screen.
- **Kuma-matched theme.** The Material 3 theme (`ui/theme`) uses Uptime Kuma's own
  palette (from its `vars.scss`) for light and dark mode by default, with an opt-in
  Material You mode. Status colors always stay Kuma-semantic (they come from `StatusUi`,
  not the scheme), so up/down/pending/maintenance read the same regardless of theme.

For the code map and deeper notes, see the `docs/` folder in the repository.
