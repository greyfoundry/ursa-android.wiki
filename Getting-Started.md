# Getting Started

If you upgrade a Kuma server from v2 to the verified v3 beta.4, sign in again once.
Kuma changed its authentication system; a v2 JWT cannot become a v3 cookie session.
Your saved connection settings and access headers remain available. Keep beta
servers isolated from production and follow Kuma's database backup/migration guide.

A short checklist to go from a fresh install to watching your monitors.

## Quick checklist

- [ ] Uptime Kuma is running and reachable from your phone's network
- [ ] You know your Kuma URL, username, and password
- [ ] URSA is installed ([Installation](Installation))
- [ ] Add your server and log in (below)
- [ ] Optional: enable push ([Push Notifications](Push-Notifications))

## 1. Connect to your server

On the login screen, enter your Uptime Kuma address, for example:

- `https://kuma.example.com`
- `http://192.168.1.10:3001` (a plain-HTTP instance on your LAN)

If you leave off `http://` or `https://`, URSA assumes `https://`.

**Behind Pangolin or another access proxy?** Expand **Access headers** and add the
header names and values required by the proxy. Up to eight are stored encrypted per
server; values are masked and are not shown again after save.

**Self-signed certificate?** If your instance uses HTTPS with a self-signed
certificate, tick "Trust self-signed certificate" for that connection. Only do this
for servers you control. See [Security](Security) for what this means.

## 2. Log in

Enter your username and password. If your account has two-factor authentication (2FA)
enabled, URSA asks for your current 6-digit code. URSA stores only the resulting
session, never your password, and it is encrypted on the device.

## 3. Find your way around

URSA opens on Home and has four primary destinations:

- **Home** - an attention-first summary of every saved server. Expand a server card
  for connection health, or refresh all saved servers with at most two temporary
  connections at a time.
- **Monitors** - the active server's live inventory. Search, filter, sort, save a
  view, change row density, or use the three-dot menu for monitor management.
- **Incidents** - switch between Kuma transition history and Android device-alert
  groups. Reliability summaries, encrypted notes, and redacted sharing stay explicit
  about which source they use.
- **Browse** - maintenance, public status pages, notifications, certificates,
  domains, event and aggregate views, exports, presets, imports, saved servers, and
  Settings. Browse search uses safe local metadata and excludes secrets and full URLs.

On wider windows URSA uses a navigation rail and can keep the monitor inventory beside
the selected detail. It is the same information architecture, not a separate tablet UI.

## 4. Watch a monitor in detail

Tap any monitor to open it:

- A **status pill**, current ping, and uptime.
- An **Overview, History, and Configuration** workspace.
- Quick history windows over **6h, 24h, 7d, or 30d**, plus an exact custom range
  within the retained 30-day window.
- **TLS certificate** info for HTTPS monitors.
- **Pause** / **Resume** to stop or start its checks.
- Safe **Edit**, clone/copy/preset, and confirmed **Delete** actions. Every verified
  2.5.13 monitor type has a declared native boundary or an explicit Kuma fallback.
- If slow-response alerts are on, a per-monitor **response-time limit** field.

## 5. Slow-response alerts

In **Browse > Settings**, turn on **Slow-response alerts** and set a response-time limit (in
milliseconds). URSA then notifies you when a monitor is up but responding slower than
that limit - something Uptime Kuma itself cannot alert on. You can override the limit
per monitor from its detail screen.

## 6. Multiple servers

Add more than one Uptime Kuma server from **Browse > Servers**. Home shows all saved
servers from live, refreshed, or encrypted cached data. Selecting a server scopes
Monitors, Incidents, and management actions to it. URSA reconnects automatically if
the active connection drops.

On Android 17, the system may ask for local-network access when you explicitly test
or connect to a direct LAN address, Tailscale `100.64.0.0/10` peer address, or
`.ts.net` MagicDNS name. Unrelated public hostnames do not trigger that permission.

## 7. Public status pages

You can also view a public Uptime Kuma status page by its URL, without logging in.

## Signing out

Open **Browse > Settings** and tap **Sign out** to end the session and remove the
stored credentials for the active server.

Next: [Features and Workflows](Features-and-Workflows),
[Push Notifications](Push-Notifications), [Wear OS](Wear-OS), or
[Troubleshooting](Troubleshooting).
