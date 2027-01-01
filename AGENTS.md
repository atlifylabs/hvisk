# AGENTS.md — `atlifylabs/hvisk`

Inherits global rules from [`../standards/AGENTS.md`](../standards/AGENTS.md) and visual tokens from [`../standards/DESIGN.md`](../standards/DESIGN.md).

## Build & Test
- License: **GPL-3.0** (required by Signal `libsignal` + `RingRTC` AGPL-3.0). Do not relicense to Apache-2.0.
- Rust core: `cd rust && cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace`.
- Kotlin FFI: pin `boltffi` `0.32.1` (`cd rust/crates/still-ffi && boltffi generate kotlin`).
- Android UI & app: `gradle :still-ui:testReleaseUnitTest :signal-bridge:testReleaseUnitTest :app:assembleDebug` (or `:app:assembleRelease` with prebuilt arm64 `libstill_ffi.so`).

## Repo Invariants
- **Preserve `applicationId = "com.kongeskog.still"`** and all Room/SQLCipher DB migrations. Store UI-only prefs (such as `appearance_mode`) in separate `still_ui_prefs` `SharedPreferences`, never in Signal's encrypted DB.
- Keep `QrCode` black modules over a `#ffffff` background in Dark mode, `BarPrimary` outlined, and Settings as an open-line gear icon.
- Never trigger `sync-forum.yml` or capture screenshots of live private Signal chats.
