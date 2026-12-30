# wang-crc

[English](README.md) | 简体中文

基于 `wang-bytes` 的 CRC32（IEEE）、CRC16/Modbus 与 Adler32 校验和（十六进制字节窗口）。

## API

- `Crc32(hex) -> int64`、`Crc32Hex(hex) -> string`（8位小写十六进制）、`Crc16Modbus(hex) -> int64`、`Adler32(hex) -> int64`。
- 输入必须为完整偶数长度十六进制，大小写均可，空字节合法。非法字符或奇数长度时数值 API 返回 -1，Crc32Hex 返回空字符串；该值不是有效校验和。CRC/Adler 不能提供认证或防篡改。

## 依赖示例

```toml
[dependencies]
ByteCodec = { git = "https://github.com/neko233-com/wang-bytes", branch = "main" }
Crc = { git = "https://github.com/neko233-com/wang-crc", branch = "main" }
```

## 测试

```bash
CWANG=0 wang test tests/Crc.test.wang
CWANG=0 wang test --native tests/Crc.test.wang
```

规范导入名为 `Crc` 与 `ByteCodec`；锁定已验证依赖 e5fda831df8bcdfb8f518cdf58fb2223ad042fce。发行包身份不变，main 版本 0.2.0；旧标签未修改。实际 Mac CWANG=0 b7c9 编译器严格检查和 3/3 VM 测试通过，未新增原生或跨平台证明。
