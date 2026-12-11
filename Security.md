# Security

URSA connects only to servers you already control and stores as little as possible.
Its full security posture is mapped to the OWASP Mobile Application Security
Verification Standard (MASVS) in
[docs/security.mdx](https://github.com/greyfoundry/ursa-android/blob/main/docs/security.mdx).
This page is a short summary.

## What URSA protects

- **Credentials at rest.** After login the session token and any explicit access
  headers are stored encrypted
  with AES-256-GCM (Tink) under a master key held in the Android Keystore. Your
  password and TOTP are never written to disk.
- **Session isolation.** V2 uses JWTs; the verified v3 preview uses cookies scoped
  to the exact configured scheme, host and port. Authentication redirects are
  disabled, and 2FA challenge cookies stay in memory. Phone and Wear use the same
  validator; private v3 pairing requires an updated watch.
- **App lock.** Widget setup requires the existing biometric/device-credential
  proof before loading private names. Cancelling leaves the widget unchanged;
  reopening after backgrounding requires a new unlock.
- **Transport.** All traffic uses TLS by default (OkHttp for the live connection,
  Ktor for status pages).
- **Screen contents.** URSA starts secure, then applies the persisted Screenshot
  protection mode at runtime: Off, Sensitive screens only, or Always. Sensitive mode
  protects login, connection credentials/access headers, monitor secret fields, and
  notification setup while ordinary dashboards remain capturable.
- **Push surface.** The push service is not exported, and push payloads are treated
  as untrusted input (parsed tolerantly, render-only).
- **Deep links.** Private routes contain a one-way server scope and local ID, never a
  URL, token, header, or credential, and resolve only saved records.
- **Privacy.** No analytics or telemetry. Normal traffic goes to your server and push
  distributor. A manual update check contacts only URSA's official GitHub release
  endpoint without an identifier and never downloads or installs an APK.

## Deliberate trade-offs for self-hosting

- **Self-signed certificates.** Trusting one is opt-in per connection and clearly
  labelled. URSA pins the first valid leaf certificate for that connection session
  while retaining hostname verification. Only enable it for servers you control.
- **Plain HTTP.** Allowed so plain-HTTP self-hosted instances work. Prefer HTTPS.

These are documented, tracked items, not accidents. Optional biometric/device-
credential lock is implemented. Per-connection policy gates cleartext HTTP, and
backups and device transfer are disabled for both phone and Wear app data.

## Reporting a vulnerability

Please report privately, not in public issues. See the
[Security Policy](https://github.com/greyfoundry/ursa-android/blob/main/SECURITY.md).
