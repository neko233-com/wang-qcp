---
name: wang-qcp
description: "Use bounded QCP UDP frames and stop-and-wait ARQ state."
---

<!-- wang-library-agent-skill:v1 -->
# wang-qcp

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-qcp`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `1ce108dbdcbaeb5e22c7403de9ec8d3e0020f77c` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `qcp = { git = "https://github.com/neko233-com/wang-qcp", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import qcp;`. Do not silently update an existing lock.

## Choose the API

`NewPacket`, `Encode`, `Decode`, `OpenSession`, `QueueData`, `AcceptAck`, `Retransmit`

- Check checksum/frame decode before ACK and maintain per-session retransmit/expiry state with explicit time inputs.

## Boundaries

- No congestion control, fragmentation, TLS or public-network reliability guarantee. Use small local tests only.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Qcp.test.wang`.
- Example from repo root: `wang test tests/Qcp.test.wang --strict -j 1` and `wang test tests/Qcp.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
