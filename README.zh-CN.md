# redis

[English](README.md) | 简体中文

基于 `std.net` 与纯 Lin TLS 1.3（`lin-community/tls`）的 [Lin](https://github.com/linlang-dev/lin) RESP2/RESP3 Redis 客户端库，提供完整的流式协议编解码器、命令构建器、管道（Pipeline）、常用 Redis 命令封装与统一的 `Plain | Tls` 传输层。

## 特性

- **完整 RESP2 & RESP3 编解码**
  - 支持 Simple Strings（`+`）、Simple Errors（`-`）、Integers（`:`）、Bulk Strings（`$`）、Arrays（`*`）、Nulls（`$-1` / `*-1` / `_`）、Booleans（`#`）、Doubles（`,`，含 `inf`/`-inf`/`nan`）、Big Numbers（`(`）、Bulk Errors（`!`）、Verbatim Strings（`=`）、Maps（`%`）、Sets（`~`）、Pushes（`>`）与 Attributes（`|`）。
  - 流式缓冲 `Decoder`（`Feed` / `DecodeNext` / `DecodeFromReader`），内置嵌套深度保护与结构化 `RedisError` 诊断。
- **连接池与会话管理**
  - 基于 `std.net` v2 的统一 `Transport`（`Plain(net.TcpStream) | Tls(tls.TlsStream)`），支持 IPv4/IPv6（含 `::1`）、零拷贝 `io.WriteAll` 写入、持久化头偏移读缓冲、读写超时、健康状态追踪（`IsHealthy`）、`AUTH`（传统与 ACL）、`HELLO 2/3` 协商与 `SELECT`。
  - 并发安全的有界连接池 `Pool`（`Pool.Open`、`Do`、`Exec`、`Pipeline`、`WithClient`、`Stats`、`Close`），自动淘汰不健康连接。
- **TLS 1.3 传输与 `smart-socket` 适配器（`HAS_NET`）**
  - 设置 `Options.tlsEnabled = true` 即可协商真实 TLS 1.3 连接。默认校验证书链与主机名（使用系统根证书或自定义 `rootCaPem`）；证书错误或主机名不匹配直接拒收并关闭连接，绝不降级回明文。支持 IPv6 与 `serverName` 覆盖。
  - `smart-socket ^0.2.3` 帧协议与传输适配器（`src/smart_socket_transport.lin`）：提供 `RespClientProtocol`（基于 `ReadBuffer` 的零拷贝 RESP2/RESP3 解码）、`EncodeCommandShared` / `EncodePipelineShared`（`SharedBytes` 管道合批）、异步 Pub/Sub Push 路由（`RespSocketClient.RecvPush` / `WithPushHandler`）以及 TLS 1.3 `CustomTransport` 钩子（`TlsCustomTransport`、`RedisTlsTransportAdapter`）。
- **命令构建器与常用封装**
  - 通用 `Do`、`Exec`、`Command` 构建器与 `Pipeline`。
  - 类型化辅助接口：`Ping`、`Get`、`GetDel`、`MGet`、`Set`、`SetEx`、`SetPx`、`SetWithOptions`（`EX`/`PX`/`NX`/`XX`/`KEEPTTL`）、`Del`、`Expire`、`PExpire`、`Ttl`、`PTtl`、`Exists`、`Incr`/`IncrBy`、`Decr`/`DecrBy`、`HSet`/`HSetMany`、`HGet`、`HDel`、`HGetAll`（兼容 RESP2 数组与 RESP3 Map）、`LPush`/`RPush`、`LPop`/`RPop`、`LRange`、`Eval`/`EvalSha`/`ScriptLoad`、`Publish`。
- **纯 Lin 边界**
  - 零 FFI、零 C 绑定、零外部进程，仅依赖纯 Lin 标准库与纯 Lin 包 `lin-community/tls`。离线测试套件覆盖回环 TCP/IPv6、自签 Ed25519 CA 的真实 TLS 1.3 握手、证书/主机名拒绝以及 `--race` 测试。

## 近期变更（`0.2.7`）

- 将 `Decoder` 与 `RespSliceCursor` 中的 CRLF 扫描升级为 `@NoGC` 64 位 SWAR（`core.mem.ReadUnaligned[U64]`）与单遍 `@NoGC` 整数行解析，并实现 `Decoder.MaybeCompact` 原地零分配压缩。
- 新增零分配缓冲复用 API：`EncodeCommandInto`、`AppendCommandBytes`、`EncodePipelineInto`、`Command.EncodeInto`、`Decoder.DecodeReplyInto`、`Client.ReadReplyInto`、`Client.GetInto` 与 `Client.PipelineInto`。
- `Client.Do`、`Client.Set` 与 `Client.Pipeline` / `PipelineInto` 复用实例级 `writeBuf`，对含 `>= 512 B` 参数的管道批次采用 `WriteAllVectored`（`writev`）零拷贝聚集写入。
- 降低 `Pool` 锁竞争与堆分配：无锁 `atomic.Bool` 关闭检查、消除借还路径上全部 4 次 `box` 分配，并以事件驱动 `Channel.RecvTimeoutMs` 替代 1 ms 轮询休眠。

## 性能基准

测于 Apple M6（`aarch64-macos`）、Lin `0.22.0-rc.1`，`lin bench . --samples 5 --time 200ms`：

| 基准 | 中位数 | 吞吐 | B/op | allocs/op | 说明 |
| --- | ---: | ---: | ---: | ---: | --- |
| `BenchEncodeCommandSet1KB` | 548.3 ns | 1.80 GB/s | 1.3 KB | 2 | 分配 `String` 编码 |
| `BenchEncodeCommandSet1KBInto` | **383.6 ns** | **2.58 GB/s** | **0 B** | **0** | **1.43×** 提速，零分配 `EncodeInto` |
| `BenchDecodeBulk1KB` | 456.2 ns | 2.11 GB/s | 1.0 KB | 2 | 装箱 `Value` 解码 |
| `BenchDecodeBulk1KBInto` | **201.7 ns** | **4.77 GB/s** | **0 B** | **0** | **2.26×** 提速，零分配 `DecodeReplyInto` |
| `BenchDecodeLongLine1KB` | **630.0 ns** | **1.52 GB/s** | **0 B** | **0** | `@NoGC` 64 位 SWAR `\r\n` 扫描 |
| `BenchRespClientProtocolDecode` | **552.8 ns** | **1.74 GB/s** | 1.0 KB | 2 | `0.2.6` 基线为 `589.5 ns`（`1.63 GB/s`） |
| `BenchDecodeArray32Bulk` | 6.8 us | 33.4 MB/s | 2.0 KB | 46 | 32 元素混合数组 |
| `BenchClientGetInto1KB` | **39.2 us** | 24.9 MB/s | 2.8 KB | 12 | 回环 TCP 全往返 |
| `BenchClientPipeline16xSet1KB` | **114.8 us** | **136.1 MB/s** | 26.7 KB | 282 | `7.2 us/op`（`WriteAllVectored` 聚集写） |
| `BenchPoolWithClientPing` | **37.8 us** | - | 403 B | 13 | 低竞争 `Pool` 回环 |

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/redis" = "0.2.7"
```

要求 Lin `>=0.22.0`。依赖：`lin-community/tls >=0.5.0`、`lin-community/smart-socket ^0.2.3`。

然后拉取并构建：

```bash
lin fetch
lin build
```

## 快速开始

### 基础客户端用法

```lin
import redis

pub fun Main() -> I64 {
	var client = match redis.Client.Connect("127.0.0.1", 6379) {
		.Ok(c) => c
		.Err(e) => {
			Println("Connect failed: ${e}")
			return 1
		}
	}
	defer { client.Close() }

	_ = client.SetEx("greeting", "hello from lin", 60)
	if let .Ok(.Some(val)) = client.Get("greeting") {
		Println(val)
	}

	_ = client.HSet("user:1", "name", "alice")
	if let .Ok(fields) = client.HGetAll("user:1") {
		Println("name = ${fields.Get("name") ?? ""}")
	}

	0
}
```

### RESP3 协议、鉴权与选项

```lin
import redis

pub fun ConnectResp3() -> redis.Client ! redis.RedisError {
	var opts = redis.Options.Default()
	opts.host = "127.0.0.1"
	opts.port = 6379
	opts.username = "default"
	opts.password = "secret"
	opts.db = 1
	opts.protocol = 3
	opts.readTimeoutMs = 5000
	redis.Client.ConnectWithOptions(opts)
}
```

### TLS 1.3 连接

```lin
import redis

pub fun ConnectTls(rootCaPem: String) -> redis.Client ! redis.RedisError {
	var opts = redis.Options.Default()
	opts.host = "redis.example.com"
	opts.port = 6379
	opts.tlsEnabled = true
	opts.serverName = "redis.example.com" // 可选 SNI / 证书主机名覆盖
	opts.rootCaPem = rootCaPem            // 可选自定义 CA PEM；为空时使用系统根证书
	opts.readTimeoutMs = 5000
	opts.writeTimeoutMs = 5000
	redis.Client.ConnectWithOptions(opts)
}
```

> 既有明文调用保持兼容：`tlsEnabled`、`rootCaPem` 与 `serverName` 字段默认均为 `false` / `""`，旧版 `Options{...}` 字面量仍可正常编译并以明文连接。TLS 握手、证书与主机名校验失败时返回错误并关闭套接字，绝不回退为明文。

### 流式 RESP 编解码

```lin
import redis

pub fun ParseChunks() {
	var dec = redis.Decoder.New()
	dec.FeedString("*2\r\n$3\r\nfoo\r\n")
	// 帧未完整 -> 返回 .Ok(.None) 且保留缓冲数据
	dec.FeedString(":42\r\n")
	if let .Ok(.Some(val)) = dec.DecodeNext() {
		Println(val.ToString())
	}
}
```

## 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
