# Hvisk — Repository Agent Rules

Follow [`atlifylabs/standards`](https://github.com/atlifylabs/standards) and [`CLAUDE.md`](./CLAUDE.md).

- **Name:** Hvisk (*whisper* in Norwegian; formerly Still) — E-Ink Signal Client by Atlify Labs
- **License:** **GPL-3.0** (strictly isolated from `Apache-2.0` Atlify repos due to `libsignal`/`signal-cli`)
- **Live Device 1 Safety (CRITICAL):** Keep `applicationId = "com.kongeskog.still"`, existing release keystore, and Room migrations untouched. Never uninstall; install with `adb install -r`. Never send test messages to real contacts or groups (Note to Self only).
- **Zero-PII Logging:** Never log message text, phone numbers, or contact names.
- **Privacy:** Commit strictly as `kongeskog <330192975+kongeskog@users.noreply.github.com>`.
