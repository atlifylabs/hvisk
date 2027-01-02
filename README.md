# <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/hvisk-dark.svg"><img src="https://raw.githubusercontent.com/atlifylabs/standards/main/assets/logos/hvisk-light.svg" width="40" height="40" align="center" alt=""></picture> Hvisk (Whisper)

> Private messages and voice calls on E-Ink Android phones, with a high-contrast inbox and no animations.

[atlify.com/hvisk](https://atlify.com/hvisk) · [Releases](https://github.com/atlifylabs/hvisk/releases/latest) · `GPL-3.0`

---

## Architecture

| Path | Stack | Responsibility |
|---|---|---|
| `rust/` | Rust + `libsignal` + BoltFFI | Signal core crates (`still-sqlite3mc`, `still-store`, `still-signal`, `still-core`, `still-ffi`) |
| `signal-bridge/` | Kotlin + RingRTC | Foreground service, Android Keystore key wrapping, wake locks, voice calls (`SignalClient` boundary) |
| `still-ui/` | Kotlin + Compose + MMD | Monochrome E-Ink screens built with Mudita Mindful Design (`com.mudita:MMD`) |
| `app/` | Kotlin | Activity, navigation, and in-memory encrypted media viewing and playback |
| `tools/` | Bash | Signed release script (`release-apk.sh`) and desktop QR linking helper (`show-link-code.sh`) |

## Quickstart

Requires Rust (`aarch64-linux-android`, plus `x86_64-linux-android` for emulators), `boltffi_cli` 0.32.1, JDK 17+, Android SDK (platform 35, build-tools `34.0.0`, NDK 27.1), and Gradle 8.10.

```bash
# 1. Build native Rust libraries and generate Kotlin FFI bindings
(cd rust/crates/still-ffi && boltffi pack android --release)

# 2. Run release unit tests
gradle testReleaseUnitTest

# 3. Assemble APK (or run ./tools/release-apk.sh for signed releases)
gradle assembleRelease

# 4. Only upgrade with a compatible signer and signing lineage.
# Use the final signed artifact from tools/release-apk.sh or GitHub Releases.
```

Layout and emulator builds: `gradle assemblePreview` (side-by-side R8 `.rust` build) and `gradle assembleDebug -Pemulator` (includes `DemoActivity` with synthetic data).

Keep the installed app and its database intact if Android refuses an upgrade. A debug-signed release build cannot replace a production install.

## Dependency updates

The weekly workflow proposes Signal dependency updates in a pull request. It runs the Rust checks and a separate Android debug build without loading release keys. Review the changes, verify the version and user agent, then use the regular release workflow for signing and publishing.

## Technical Notes

- **Account compatibility.** Link Hvisk to an existing Signal account from the official app. You can later promote the linked phone to your primary device.
- **Android ID** `com.atlify.hvisk` starts with separate storage. Use a supported Signal linking flow. Previous message history and account keys do not transfer automatically.
- **Storage encryption:** SQLite uses `sqlite3mc` (SQLCipher v4, `AES-256-CBC` + `HMAC-SHA512`) under a 256-bit key wrapped by hardware Android Keystore (`AES-256-GCM`). Attachments use chunked `AES-256-GCM-SIV` (`.stla`) decrypted in memory; Rust heap is zeroed on free via `zeroizing-alloc`.
- **Upstream `libsignal` expiry:** Signal servers expire client builds ~90 days after release (Hvisk warns at 60 days). Bump `libsignal` in `rust/Cargo.toml`, update `USER_AGENT` and `LIBRARIES_UPDATED` in `rust/crates/still-signal/src/env.rs`, and rebuild bindings.
- **Unofficial client:** Hvisk is not affiliated with or endorsed by Signal or Mudita. Screenshot assets live under `docs/screenshots/` for [atlify.com/hvisk](https://atlify.com/hvisk).

## License

GPL-3.0. See [LICENSE](./LICENSE). Hvisk links Signal's [libsignal](https://github.com/signalapp/libsignal) and [RingRTC](https://github.com/signalapp/ringrtc) (AGPL-3.0), with protocol flows adapted from [signal-cli](https://github.com/AsamK/signal-cli) (GPL-3.0). All other Atlify repositories are Apache-2.0.
