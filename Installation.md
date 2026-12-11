# Installation

URSA runs on Android 8.0 (Oreo) and newer.

## Install from F-Droid (recommended)

Install [URSA on F-Droid](https://f-droid.org/packages/dev.astoris.ursa/) for normal
store updates. F-Droid rebuilds tagged source to verify the reproducible FOSS APK,
then distributes it with the original developer's signature.

## Install a GitHub release

1. Go to the repository's [Releases](https://github.com/greyfoundry/ursa-android/releases).
2. Download `ursa-vX.Y.Z.apk` for the signed GitHub phone build, or
   `ursa-fdroid-vX.Y.Z.apk` for the reproducible phone flavor without the optional
   Wear Data Layer bridge.
3. On your phone, open the file and allow installation from your browser or files app
   if prompted. This is normal for apps installed outside a store.

Every release APK is **signed** and ships with a CycloneDX SBOM, SHA-256 checksums,
and a build-provenance attestation, so you can verify what you installed.

## Install the Wear OS companion (optional)

If you have a Wear OS watch, there is a separate `ursa-wear-vX.Y.Z.apk` on the same
Releases page. It is sideloaded directly on the watch:

1. On the watch: **Settings > System > About**, tap **Build number** seven times to
   enable developer options, then turn on **ADB debugging** (and Wireless debugging).
2. From your computer: `adb connect <watch-ip>:<port>` (or connect over USB), then
   `adb install ursa-wear-vX.Y.Z.apk`.
3. See [Wear OS](Wear-OS) for public-page setup, tiles/complications, and optional
   same-signed phone pairing.

## Build from source

You need Android Studio (its bundled JDK is fine) and the Android SDK.

```
git clone https://github.com/greyfoundry/ursa-android.git
cd ursa-android
./gradlew :app:assembleFdroidDebug :app:assembleGithubDebug
./gradlew :wear:assembleFdroidDebug :wear:assembleGithubDebug
```

Copy the APK from the module's `build/outputs/apk/<flavor>/debug/` directory to
your device, or install it over USB with `adb install`.
For a full development setup, see [Building and Testing](Building-and-Testing).

Next: [Getting Started](Getting-Started).
