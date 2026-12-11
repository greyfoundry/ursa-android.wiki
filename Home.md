# URSA Wiki

**URSA** is a native Android companion for
[Uptime Kuma](https://github.com/louislam/uptime-kuma). It puts every saved server
on one attention-first Home screen, keeps the active server live, and delivers push
through UnifiedPush without Firebase, a hosted relay, or a paid tier.

## Start here

- [Installation](Installation) - choose the F-Droid, GitHub phone, or Wear APK
- [Getting Started](Getting-Started) - connect, sign in, and learn the four main destinations
- [Features and Workflows](Features-and-Workflows) - practical examples for monitoring,
  incidents, exports, management, privacy, and multiple servers
- [Push Notifications](Push-Notifications) - managed Webhook setup and device alert policy
- [Wear OS](Wear-OS) - public or privately paired watch setup
- [Troubleshooting](Troubleshooting) - connection, Android 17, push, and Wear fixes
- [FAQ](FAQ) - short answers to common questions

## The product in one minute

- **Home** summarizes every saved Kuma server from live, refreshed, or encrypted
  cached data and puts affected or stale servers first.
- **Monitors** gives the active server a searchable, filterable inventory and an
  Overview, History, and Configuration workspace for each monitor.
- **Incidents** separates durable Kuma transition history from local Android alert
  groups, with reliability summaries, private notes, and redacted sharing.
- **Browse** makes secondary tools visible: maintenance, status pages, notifications,
  certificates, domains, event and aggregate views, exports, presets, imports,
  servers, and settings.

URSA supports all monitor types in the verified Uptime Kuma 2.5.13 catalogue through
either a safe native editor or an explicit Kuma browser fallback. It is a focused
client, not a second server: account, database, API-key, Docker-host,
remote-browser, and other server administration stay in Kuma.

## Privacy and ownership

- Credentials, sessions, access headers, caches, private notes, and local alert
  policy are encrypted at rest.
- Custom per-server headers support Pangolin, Cloudflare Access, and similar gates.
- Screenshot protection can be Off, Sensitive screens only, or Always.
- No ads, analytics, paywalls, subscription, or premium tier.

## Developer documentation

- [Architecture](Architecture) - data flow, ownership, and module boundaries
- [Building and Testing](Building-and-Testing) - current toolchain and exact commands
- [Network and Protocol](Network-and-Protocol) - verified Kuma 2.4.0 through 2.5.13 and exact v3 beta.4 preview
- [Push Internals](Push-Internals) - the UnifiedPush receive and policy path
- [Security](Security) - the user-facing security model
- [Contributing](Contributing) - scope, conventions, and pull requests
