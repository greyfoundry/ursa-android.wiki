# Architecture

URSA is a thin, reactive client. A network layer parses Uptime Kuma's wire formats
into clean domain models, repositories expose those as flows, and Compose renders
them. Nothing is stored server-side, and the app holds as little as possible.

## Data flow

```
Uptime Kuma  --Socket.IO-->  core.network (adapter: parse/normalize wire -> domain)
             --REST (Ktor)->        |
                                     v
                             data.repository (StateFlow<DomainModel>, single source of truth)
                                     v
                             ui.* (Compose, collectAsStateWithLifecycle)

core.storage (DataStore + Tink)  --credentials/JWT-->  core.network (login/loginByToken)
distributor (ntfy)  --push-->  core.push (UnifiedPush service)  -->  system notification
```

## Layers

- **core.network** - one Socket.IO connection per active server (auth, live monitor
  status, heartbeats, certificates, pause/resume) plus a Ktor REST client for public
  status pages. All of Kuma's wire quirks are isolated here. See
  [Network and Protocol](Network-and-Protocol).
- **core.storage** - DataStore Preferences with Tink AES-256-GCM encryption at rest;
  the master key lives in the Android Keystore. Only the session token is persisted.
- **core.push** - the UnifiedPush receive path and notification rendering. See
  [Push Internals](Push-Internals).
- **data.model** - the domain types (monitors, heartbeats, certificates, status
  pages).
- **data.repository** - owns the active network client and exposes StateFlows as the
  single source of truth.
- **ui** - one `UrsaViewModel`; a top-level `when` in `UrsaApp` picks the screen from
  state (no navigation library for the current, small screen set). System back is
  handled per screen.

## Principles

- **Verify before you model.** Uptime Kuma's socket API is internal and unstable, so
  every wire shape URSA relies on was captured from a live instance.
- **One adapter owns the quirks.** Positional socket events, snake_case vs camelCase
  fields, and double-encoded JSON are all handled in the network layer and nowhere
  else.
- **State-driven UI.** Routing is a function of ViewModel state. Reconnects keep the
  list visible with a status banner rather than bouncing to the login screen.
- **Kuma-matched theme.** The Material 3 theme (`ui/theme`) uses Uptime Kuma's own
  palette (from its `vars.scss`) for light and dark mode, and a status-pill badge
  matching Kuma's, so the app feels familiar to existing Kuma users.

For the code map and deeper notes, see the `docs/` folder in the repository.
