# wang-crc

English | [简体中文](README-CN.md)

CRC32 (IEEE), CRC16/Modbus and Adler32 checksums over hex byte windows, built on `wang-bytes`.

## API

- `Crc32(hex) -> int64`, `Crc32Hex(hex) -> string` (8 lowercase hex).
- `Crc16Modbus(hex) -> int64`, `Adler32(hex) -> int64`.
- Input is complete even-length case-insensitive hexadecimal; empty bytes valid. Invalid hexadecimal or an odd-length input returns `-1` from numeric APIs, or empty string from `Crc32Hex`. The sentinel is never a valid checksum. CRC/Adler detect accidental corruption, not authentication.

## Dependency example

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Crc = { git = "https://github.com/neko233-com/wang-crc", branch = "main" }
```

## Test

```bash
CWANG=0 wang test tests/Crc.test.wang
CWANG=0 wang test --native tests/Crc.test.wang
```

Canonical dependency imports are exact `Crc` and `ByteCodec`; retain a reviewed lock pinned to ByteCodec `e5fda831df8bcdfb8f518cdf58fb2223ad042fce`. Package distribution identity unchanged, version 0.2.0 on main; older tags unchanged. Actual Mac primary CWANG=0 b7c9c8a64b3e59d69c2d40139d49d520bb4056db38e4ac94c7d5b29cd414964b: strict package and test source, 3/3 VM tests. No new native/platform proof.
