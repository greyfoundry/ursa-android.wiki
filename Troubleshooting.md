# Troubleshooting

## Cannot connect to the server

- **Check the address and scheme.** Try the full URL including `http://` or
  `https://` and the port if it is non-standard (Kuma's default is `3001`).
- **Reachable from the phone?** Your phone must be able to reach the server. A LAN
  address like `192.168.x.x` only works on the same network (or over your VPN).
- **Reverse proxy?** Make sure it forwards WebSocket connections. URSA's live
  connection uses Socket.IO, which needs WebSocket upgrade support.
- **Cloudflare Tunnel?** Works, as long as WebSockets are allowed (they are by
  default).
- **Pangolin or access proxy?** Edit the server and add its required names/values
  under **Access headers**. Do not paste tokens into the server URL.
- **Android 17 LAN prompt?** Allow local-network access when testing or connecting
  to a direct private address. URSA also recognizes Tailscale's `100.64.0.0/10`
  peer range and `.ts.net` MagicDNS names. Unrelated public hostnames do not request it.
- **Tailscale plus self-signed TLS?** Confirm the `.ts.net` name works in the phone
  browser, grant the Android local-network prompt, then enable **Trust self-signed
  certificate** only for the saved connection you control.

## HTTPS with a self-signed certificate

If your instance uses a self-signed certificate, the connection will fail until you
tick **Trust self-signed certificate** for that connection. Only do this for servers
you control. See [Security](Security).

## Plain HTTP instance

URSA allows plain-HTTP connections for self-hosted instances. Just use an `http://`
URL. Prefer HTTPS whenever you can.

## Login fails or 2FA keeps asking

- Double-check the username and password in the Kuma web UI.
- For 2FA, enter the current 6-digit code from your authenticator; codes expire
  quickly, so try a fresh one.
- If the banner says the saved session expired, use **Manage** and sign in again.

## No distributor found (push)

- Install a UnifiedPush distributor such as ntfy, then tap **Refresh** on the Push
  screen.

## Push notifications are not arriving

- **Permission**: make sure notifications are allowed (Android 13 and newer).
- **Managed setup**: confirm URSA shows its marked Kuma Webhook as configured and
  assigned to the intended monitor (or as a default).
- **Two tests**: run **Test phone notification** first, then **Test through Kuma**.
  The first isolates Android settings; the second includes Kuma and the distributor.
- **Manual setup**: if you intentionally configured Kuma yourself, use
  `application/json`, attach the Webhook to the monitor, and ensure ntfy's endpoint
  includes `up=1`.
- **Battery optimization**: some phones aggressively restrict background apps.
  Exclude your distributor (e.g. ntfy) from battery optimization so it can receive
  pushes reliably.
- **Test path**: trigger a real state change (pause/resume or stop a service) rather
  than waiting for an incident.

Open **Browse > Notifications** for registration, managed setup, both tests, delivery
diagnostics, channel settings, quiet hours, dependencies, and group thresholds.

## Screenshots are blank or blocked

Open **Browse > Settings > Screenshot protection**. Choose **Off** for unrestricted
captures or **Sensitive screens only** to keep secret-bearing screens blocked while
allowing Home, Monitors, Incidents, Browse, and ordinary detail screens. A fresh or
unreadable preference fails closed to Always until the saved setting loads.

## Wear OS shows "Tap to set up" or "No data"

- **"Tap to set up"** - no status-page URL saved yet. Tap the tile and enter your
  Uptime Kuma status-page URL (for example `https://kuma.example.com/status/home`).
- **"No data"** - the URL could not be reached or is not a public status page. Confirm
  the status page is published in Kuma, the URL is exactly the status-page address, and
  the watch can reach it through your phone's network. See [Wear OS](Wear-OS).
- **Private pairing unavailable** - use the phone APK from GitHub Releases, confirm
  both apps share the same signing identity, and keep both devices connected. The
  F-Droid phone intentionally omits the Data Layer sender.

## Still stuck?

Open a [Discussion](https://github.com/greyfoundry/ursa-android/discussions) or,
if it looks like a bug, an [issue](https://github.com/greyfoundry/ursa-android/issues).
For anything security-related, please follow the
[Security Policy](https://github.com/greyfoundry/ursa-android/blob/main/SECURITY.md).
