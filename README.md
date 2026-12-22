# redis

Pure-Lin RESP2/RESP3 Redis client library built on `std.net` and pure-Lin TLS 1.3 (`lin-community/tls`), featuring a streaming protocol codec, command builder, pipelining, high-level Redis command wrappers, and a unified `Plain | Tls` transport.

基于 `std.net` 与纯 Lin TLS 1.3（`lin-community/tls`）的 [Lin](https://github.com/linlang-dev/lin) RESP2/RESP3 Redis 客户端库，提供完整的流式协议编解码器、命令构建器、管道（Pipeline）、常用 Redis 命令封装与统一的 `Plain | Tls` 传输层。

---

## Features / 特性

- **Complete RESP2 & RESP3 Codec / 完整 RESP2 & RESP3 编解码**
  - Supports Simple Strings (`+`), Simple Errors (`-`), Integers (`:`), Bulk Strings (`$`), Arrays (`*`), Nulls (`$-1` / `*-1` / `_`), Booleans (`#`), Doubles (`,` including `inf`/`-inf`/`nan`), Big Numbers (`(`), Bulk Errors (`!`), Verbatim Strings (`=`), Maps (`%`), Sets (`~`), Pushes (`>`), and Attributes (`|`).
  - Streaming buffered `Decoder` (`Feed` / `DecodeNext` / `DecodeFromReader`) with nesting-depth protection and structured `RedisError` diagnostics.
- **Connection & Pool Management / 连接池与会话管理**
  - Unified `Transport` (`Plain(net.TcpStream) | Tls(tls.TlsStream)`) over `std.net` v2 with IPv4/IPv6 resolution (including `::1`), zero-copy `io.WriteAll` writes, a persistent head-offset read buffer, read/write timeouts, connection health tracking (`IsHealthy`), `AUTH` (legacy & ACL), `HELLO 2/3` negotiation, and `SELECT`.
  - Concurrency-safe bounded `Pool` (`Pool.Open`, `Do`, `Exec`, `Pipeline`, `WithClient`, `Stats`, `Close`) with automatic unhealthy connection eviction.
- **TLS 1.3 Transport / TLS 1.3 传输**
  - Set `Options.tlsEnabled = true` to negotiate a real TLS 1.3 connection. Server certificates and hostnames are verified by default (system roots or a custom `rootCaPem`); a bad certificate or hostname mismatch is rejected and never downgraded to plaintext. IPv6 and `serverName` override are supported.
- **Command Builder & Wrappers / 命令构建器与常用封装**
  - Generic `Do`, `Exec`, `Command` builder, and `Pipeline`.
  - Typed helpers: `Ping`, `Get`, `GetDel`, `MGet`, `Set`, `SetEx`, `SetPx`, `SetWithOptions` (`EX`/`PX`/`NX`/`XX`/`KEEPTTL`), `Del`, `Expire`, `PExpire`, `Ttl`, `PTtl`, `Exists`, `Incr`/`IncrBy`, `Decr`/`DecrBy`, `HSet`/`HSetMany`, `HGet`, `HDel`, `HGetAll` (RESP2 array & RESP3 map), `LPush`/`RPush`, `LPop`/`RPop`, `LRange`, `Eval`/`EvalSha`/`ScriptLoad`, `Publish`.
- **Pure-Lin Boundary / 纯 Lin 边界**
  - No FFI, C bindings, or external processes: only the pure-Lin standard library and pure-Lin `lin-community/tls` dependency. Full offline test suite covering loopback TCP/IPv6, real TLS 1.3 handshakes with a self-signed Ed25519 CA, certificate/hostname rejection, and `--race` tests.

---

## Installation / 安装

Add `lin-community/redis` to your `lin.toml` / 在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/redis" = "^0.2.3"
```

Then fetch and build / 拉取并构建：

```bash
lin fetch
lin build
```

---

## Quick Start / 快速开始

### Basic Client Usage / 基础客户端用法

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

### RESP3, Authentication & Options / RESP3 协议、鉴权与选项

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

### TLS 1.3 Connection / TLS 1.3 连接

```lin
import redis

pub fun ConnectTls(rootCaPem: String) -> redis.Client ! redis.RedisError {
	var opts = redis.Options.Default()
	opts.host = "redis.example.com"
	opts.port = 6379
	opts.tlsEnabled = true
	opts.serverName = "redis.example.com" // optional SNI / certificate hostname override
	opts.rootCaPem = rootCaPem            // optional custom CA PEM; empty uses system roots
	opts.readTimeoutMs = 5000
	opts.writeTimeoutMs = 5000
	redis.Client.ConnectWithOptions(opts)
}
```

> Existing plaintext callers stay compatible: the new `tlsEnabled`, `rootCaPem`, and `serverName` fields all default to `false` / `""`, so `Options{...}` literals written before TLS support continue to compile and connect in plaintext. TLS handshake, certificate, and hostname verification failures return an error and close the socket; they never fall back to plaintext.

### Streaming RESP Codec / 流式 RESP 编解码

```lin
import redis

pub fun ParseChunks() {
	var dec = redis.Decoder.New()
	dec.FeedString("*2\r\n$3\r\nfoo\r\n")
	// Incomplete frame -> returns .Ok(.None) without losing buffered bytes
	dec.FeedString(":42\r\n")
	if let .Ok(.Some(val)) = dec.DecodeNext() {
		Println(val.ToString())
	}
}
```

---

## Development / 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License / 许可证

[Apache-2.0](LICENSE)
