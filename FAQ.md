# FAQ

**Does URSA have a dark mode?**
Yes. URSA follows your system light/dark setting automatically, using Uptime Kuma's own
palette. Prefer your wallpaper colors? Turn on **Material You** in Settings (Android 12+).

**Can it alert me when a monitor is slow (not just down)?**
Yes. Open **Browse > Settings**, turn on **Slow-response alerts**, and set a response-time limit. URSA
notifies you when a monitor is up but responding slower than that limit, globally or
per monitor. Uptime Kuma itself has no such trigger.

**Can I get alerts on my watch?**
Yes. The separate Wear app has a dashboard, detail view, tile, complications, and
optional confirmed pairing for private monitor actions. Normal phone notifications
can also mirror through Wear OS. See [Wear OS](Wear-OS).

**Will it feel familiar if I already use Uptime Kuma?**
That is the goal. URSA uses Uptime Kuma's own colors and status conventions (the same
green/red/orange/blue for up/down/pending/maintenance, the same rounded status
badges), so you should not have to relearn anything. Only the icons and imagery
differ.

**Does URSA need Google Play Services or Firebase?**
Push uses UnifiedPush and never Firebase. The F-Droid phone and Wear flavors contain
no Google Play Services. GitHub builds include only the optional Wear Data Layer
bridge used for confirmed same-signed phone-to-watch pairing.

**Does it work with Pangolin, a reverse proxy, or Cloudflare Tunnel?**
Yes. URSA connects over standard HTTPS and WebSocket, so any transport your instance
sits behind works as long as WebSockets are allowed. For an access layer, add up to
eight custom headers to the server connection; sensitive values stay encrypted.

**Can I connect to more than one Uptime Kuma server?**
Yes. Add multiple servers and switch between them.

**Does URSA store my password?**
No. After login it keeps only the session token, encrypted on the device with a key
held in the Android Keystore. See [Security](Security).

**Can I create or edit monitors from the app?**
Yes. Every monitor type in the verified Uptime Kuma 2.5.13 catalogue has a safe native
creation/editing boundary or an explicit Kuma browser fallback. URSA also handles
notification assignment, groups, tags, previewed bulk edits, cloning, encrypted
credential-free presets, cross-server sanitized copies, validated CSV/TXT import,
all six maintenance strategies, and native SFTP password/private-key setup. Unknown
fields are preserved, while account and server administration remain in Kuma.

**Can I take screenshots?**
Yes, if your selected policy allows it. In **Browse > Settings > Screenshot protection**,
choose Off, Sensitive screens only, or Always. Sensitive mode protects credentials,
tokens, custom headers, and notification setup while ordinary dashboards remain
capturable for support and bug reports.

**Which Android version do I need?**
Android 8.0 (Oreo) or newer.

**Is it on F-Droid or Google Play?**
Signed APKs are on the
[Releases](https://github.com/greyfoundry/ursa-android/releases) page and the phone app
is on [F-Droid](https://f-droid.org/packages/dev.astoris.ursa/). It is not on Google Play.

**Will push drain my battery?**
Push flows through your distributor (e.g. ntfy), not a constantly running URSA
service, so the impact is small. If pushes are unreliable, exclude the distributor
from battery optimization.

**Which Uptime Kuma versions are supported?**
URSA is verified against stable Kuma 2.4.0 through 2.5.13 and the exact
3.0.0-beta.4 preview. V3 password/TOTP login restores encrypted cookie sessions;
v2 JWT sessions continue to work. Other releases retain conservative write gates
until their wire contracts are checked. Kuma previews are for testing, not production upgrades.

**Something is wrong or missing.**
Open a [Discussion](https://github.com/greyfoundry/ursa-android/discussions) or
an [issue](https://github.com/greyfoundry/ursa-android/issues).
