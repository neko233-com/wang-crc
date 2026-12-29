---
name: wang-crc
description: "Compute CRC32, Modbus CRC16 and Adler32 checksums over hex."
---

<!-- wang-library-agent-skill:v1 -->
# wang-crc

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-crc`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `35b611c1c1fb61f1c6967feb6af3788032ff9327` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `crc = { git = "https://github.com/neko233-com/wang-crc", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import crc;`. Do not silently update an existing lock.

## Choose the API

`Crc32`, `Crc16Modbus`, `Adler32`, `Crc32Hex`

- Choose the checksum matching the wire format and explicit hex input; compare known vectors.

## Boundaries

- CRC/Adler detects accidental corruption, not authentication or tamper protection.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Crc.test.wang`.
- Example from repo root: `wang test tests/Crc.test.wang --strict -j 1` and `wang test tests/Crc.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
