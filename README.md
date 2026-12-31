# Hvisk

Minimal monochrome E-Ink Signal client for the Mudita Kompakt, built on Signal's official Rust `libsignal` and `RingRTC` libraries.

- **Website & screenshots:** [atlify.com/hvisk](https://atlify.com/hvisk)
- **Releases:** [github.com/atlifylabs/hvisk/releases](https://github.com/atlifylabs/hvisk/releases/latest)
- **License:** GPL-3.0 (required by upstream AGPL-3.0 `libsignal` and `RingRTC`)

*Hvisk* means "whisper" in Norwegian. Hvisk is unofficial and is not affiliated with or endorsed by Signal or Mudita. Screenshot assets live under `docs/screenshots/` for the website.

> **Package & database continuity:** The Android `applicationId` remains `com.kongeskog.still` and Room migrations 1–12+ are preserved so active devices can upgrade in place with `adb install -r` without wiping keys or history.

## Repository Layout

- `rust/`: Rust Signal core (`still-sqlite3mc`, `still-store`, `still-signal`, `still-core`, `still-ffi`) built on `libsignal` and bridged to Kotlin via BoltFFI.
- `signal-bridge/`: Android service shell (foreground service, Android Keystore key wrapping, wake locks, RingRTC calls). `SignalClient` is the sole boundary used by the UI.
- `still-ui/`: Jetpack Compose screens styled with Mudita Mindful Design (`com.mudita:MMD`).
- `app/`: Activity, navigation, and in-memory media viewing/playback.
- `tools/`: Release signing script (`release-apk.sh`) and desktop QR linking helper (`show-link-code.sh`).

## Security & Storage Model

- Talks only to Signal's servers; zero analytics, crash reporting, or third-party accounts.
- Local database uses `sqlite3mc` in SQLCipher v4 mode (`AES-256-CBC` + `HMAC-SHA512`) keyed by a 256-bit key wrapped with hardware-backed Android Keystore (`AES-256-GCM`).
- Attachments are stored as chunked `AES-256-GCM-SIV` (`.stla`) files and decrypted in memory.
- Rust heap memory is zeroed on free via `zeroizing-alloc`.

## Build & Test

Requires Rust (`aarch64-linux-android`, plus `x86_64-linux-android` for emulators), `boltffi`, JDK 17+, Android SDK (platform 35, build-tools `34.0.0`, NDK 27.1), and Gradle 8.10.

```bash
# 1. Build Rust native libraries and generate Kotlin FFI bindings
(cd rust/crates/still-ffi && boltffi pack android --release)

# 2. Run release unit tests
gradle testReleaseUnitTest

# 3. Build release APK (or run ./tools/release-apk.sh for signed releases)
gradle assembleRelease

# 4. Upgrade in place (never uninstall on a live device)
adb install -r app/build/outputs/apk/release/app-release.apk
```

Debug and layout variants:

- `gradle assemblePreview` builds a side-by-side R8-minified `.rust` build.
- `gradle assembleDebug -Pemulator` builds a `.debug` build with `DemoActivity` (synthetic conversations for UI work without an account).

## Updating Upstream `libsignal`

Signal's servers expire client builds roughly three months after release (Hvisk displays an update notice at 60 days):

1. Bump the `libsignal` tag in `rust/Cargo.toml` (and `ringrtc-android` in `signal-bridge/build.gradle.kts` when needed).
2. Update `USER_AGENT` and `LIBRARIES_UPDATED` in `rust/crates/still-signal/src/env.rs`.
3. Rebuild bindings with `boltffi pack android --release` and test/assemble the APK.

## License

GPL-3.0. See [LICENSE](LICENSE). Built on Signal's [libsignal](https://github.com/signalapp/libsignal) and [RingRTC](https://github.com/signalapp/ringrtc) (AGPL-3.0), `sqlite3mc` (MIT), BoltFFI, and `zeroizing-alloc` (MIT/Apache-2.0), with protocol flow originally adapted from [signal-cli](https://github.com/AsamK/signal-cli) (GPL-3.0).

"Signal" is a trademark of Signal Technology Foundation. "Mudita" and "Kompakt" are trademarks of Mudita.
