---
name: wang-crc
description: "Compute CRC32, Modbus CRC16 and Adler32 checksums over hex."
---

<!-- wang-library-agent-skill:v1 -->
# wang-crc

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-crc`, manifest version `0.2.0`, entry `src/Crc.wang`.
- Source revision: `35b611c1c1fb61f1c6967feb6af3788032ff9327` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency alias: ByteCodec (exact reviewed lock e5fda831df8bcdfb8f518cdf58fb2223ad042fce). Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Crc.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Crc = { git = "https://github.com/neko233-com/wang-crc", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Crc;`. Do not silently update an existing lock.

## Choose the API

- `Crc32(hex) -> int64`, `Crc32Hex(hex) -> string` (8 lowercase hex).
- `Crc16Modbus(hex) -> int64`, `Adler32(hex) -> int64`.
- Input is complete even-length case-insensitive hexadecimal; empty bytes valid. Invalid hexadecimal or an odd-length input returns `-1` from numeric APIs, or empty string from `Crc32Hex`. The sentinel is never a valid checksum. CRC/Adler detect accidental corruption, not authentication.

## Boundaries

- No cryptographic guarantees or legacy lowercase import fallback.

## Local validation

- Start with `CWANG=0 wang check .`; run only the affected existing test group(s): `tests/Crc.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Crc.test.wang --strict -j 1` and `CWANG=0 wang test tests/Crc.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

Actual version 0.2 source SHA256 `2765e32ab7a945bcb358d488aaaf20c4a33b07694503705f5c6d8e4520df455b`, exact compiler b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b; strict root+test and primary VM3/3 (old vectors and new boundaries). Earlier source revision above is historical catalog provenance; do not treat it as this result.
