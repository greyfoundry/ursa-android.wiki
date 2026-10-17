# Push Notifications

URSA delivers alerts through [UnifiedPush](https://unifiedpush.org), an open push
standard. There is no relay server to run and nothing goes through Google or
Firebase. You install a small "distributor" app once, and Uptime Kuma sends alerts
straight to it.

## How it works

```
Uptime Kuma  --(Webhook)-->  distributor (e.g. ntfy)  --(push)-->  URSA
```

When a monitor changes state, Kuma posts to your personal endpoint URL. The
distributor delivers it to your phone, and URSA shows a notification.

## Setup checklist

- [ ] Install a UnifiedPush distributor (ntfy is recommended)
- [ ] In URSA, open **Browse > Notifications**, allow notifications, and select the distributor
- [ ] Use **Managed setup** to create or update URSA's marked Kuma Webhook
- [ ] Choose the monitors and whether it should be a default notification
- [ ] Run the local phone test and the end-to-end Kuma test

## 1. Install a distributor

The easiest choice is **ntfy** (open-source, free, self-hostable). Install it from
F-Droid or Google Play. You do not need to create an account for basic use.

## 2. Register in URSA

Open **Browse > Notifications**. Allow notifications when asked (Android 13 and
newer require this). Your installed distributor appears in the list; select it.
URSA then shows your **endpoint URL**.

URSA validates the endpoint and adds ntfy's required `up=1` query flag without
discarding existing query parameters.

## 3. Configure Kuma from URSA

While connected to your authenticated Kuma server, open **Managed setup**. URSA can:

1. Create or update its dedicated marked Webhook provider.
2. Assign it to selected existing monitors.
3. Make it a default for new monitors if you choose.
4. Remove only the provider URSA created, without touching unrelated notifications.

The endpoint is still visible for advanced manual setup, but copying it into Kuma is
not required for the normal managed path.

## 4. Test

First run **Test phone notification** to check Android permission/channel settings.
Then run **Test through Kuma** to exercise Kuma, the distributor, and URSA end to end.
A random marker distinguishes the requested test from unrelated alerts.

Per-monitor settings can mute alerts or choose down-only, down-and-recovery, or all
transitions. Severity, bounded delay/repeat, acknowledge/snooze, quiet hours, local
dependency suppression, per-group N-of-M thresholds, cautious shared-failure hints,
and system-owned channel sounds are configured locally in URSA. These device policies
never change Kuma's monitoring or notification rules.

## If notifications do not arrive

See [Troubleshooting](Troubleshooting#push-notifications-are-not-arriving).
