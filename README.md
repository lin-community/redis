# redis

English | [简体中文](README.zh-CN.md)

Pure-Lin RESP2/RESP3 Redis client library built on `std.net` and pure-Lin TLS 1.3 (`lin-community/tls`), featuring a streaming protocol codec, command builder, pipelining, high-level Redis command wrappers, and a unified `Plain | Tls` transport.

## Features

- **Complete RESP2 & RESP3 Codec**
  - Supports Simple Strings (`+`), Simple Errors (`-`), Integers (`:`), Bulk Strings (`$`), Arrays (`*`), Nulls (`$-1` / `*-1` / `_`), Booleans (`#`), Doubles (`,` including `inf`/`-inf`/`nan`), Big Numbers (`(`), Bulk Errors (`!`), Verbatim Strings (`=`), Maps (`%`), Sets (`~`), Pushes (`>`), and Attributes (`|`).
  - Streaming buffered `Decoder` (`Feed` / `DecodeNext` / `DecodeFromReader`) with nesting-depth protection and structured `RedisError` diagnostics.
- **Connection & Pool Management**
  - Unified `Transport` (`Plain(net.TcpStream) | Tls(tls.TlsStream)`) over `std.net` v2 with IPv4/IPv6 resolution (including `::1`), zero-copy `io.WriteAll` writes, a persistent head-offset read buffer, read/write timeouts, connection health tracking (`IsHealthy`), `AUTH` (legacy & ACL), `HELLO 2/3` negotiation, and `SELECT`.
  - Concurrency-safe bounded `Pool` (`Pool.Open`, `Do`, `Exec`, `Pipeline`, `WithClient`, `Stats`, `Close`) with automatic unhealthy connection eviction.
- **TLS 1.3 Transport & `smart-socket` Adapter (`HAS_NET`)**
  - Set `Options.tlsEnabled = true` to negotiate a real TLS 1.3 connection. Server certificates and hostnames are verified by default (system roots or a custom `rootCaPem`); a bad certificate or hostname mismatch is rejected and never downgraded to plaintext. IPv6 and `serverName` override are supported.
  - `smart-socket ^0.2.3` framing & transport adapter (`src/smart_socket_transport.lin`): `RespClientProtocol` (zero-copy RESP2/RESP3 decoding directly on `ReadBuffer`), `EncodeCommandShared` / `EncodePipelineShared` (`SharedBytes` pipelined batching), async Pub/Sub push routing (`RespSocketClient.RecvPush` / `WithPushHandler`), and verified TLS 1.3 `CustomTransport` hook (`TlsCustomTransport`, `RedisTlsTransportAdapter`).
- **Command Builder & Wrappers**
  - Generic `Do`, `Exec`, `Command` builder, and `Pipeline`.
  - Typed helpers: `Ping`, `Get`, `GetDel`, `MGet`, `Set`, `SetEx`, `SetPx`, `SetWithOptions` (`EX`/`PX`/`NX`/`XX`/`KEEPTTL`), `Del`, `Expire`, `PExpire`, `Ttl`, `PTtl`, `Exists`, `Incr`/`IncrBy`, `Decr`/`DecrBy`, `HSet`/`HSetMany`, `HGet`, `HDel`, `HGetAll` (RESP2 array & RESP3 map), `LPush`/`RPush`, `LPop`/`RPop`, `LRange`, `Eval`/`EvalSha`/`ScriptLoad`, `Publish`.
- **Pure-Lin Boundary**
  - No FFI, C bindings, or external processes: only the pure-Lin standard library and pure-Lin `lin-community/tls` dependency. Full offline test suite covering loopback TCP/IPv6, real TLS 1.3 handshakes with a self-signed Ed25519 CA, certificate/hostname rejection, and `--race` tests.

## Recent Changes (`0.2.7`)

- Replaced scalar-emulated `U8x16.EqMask` CRLF scanning with `@NoGC` 64-bit SWAR (`core.mem.ReadUnaligned[U64]`) and single-pass `@NoGC` integer line parsing across both `Decoder` and `RespSliceCursor`, plus zero-alloc in-place buffer compaction in `Decoder.MaybeCompact`.
- Added zero-alloc reusable-buffer APIs: `EncodeCommandInto`, `AppendCommandBytes`, `EncodePipelineInto`, `Command.EncodeInto`, `Decoder.DecodeReplyInto`, `Client.ReadReplyInto`, `Client.GetInto`, and `Client.PipelineInto`.
- Upgraded `Client.Do`, `Client.Set`, and `Client.Pipeline` / `PipelineInto` to reuse a per-client `writeBuf` and scatter-gather large (`>= 512 B`) pipelined payloads via `WriteAllVectored` (`writev`) without copying.
- Reduced `Pool` lock contention & heap churn: lock-free `atomic.Bool` closed check, eliminated all 4 `box` allocations per checkout/release, and replaced 1 ms sleep polling with event-driven `Channel.RecvTimeoutMs`.

## Performance Benchmarks

Measured on Apple M6 (`aarch64-macos`), Lin `0.22.0-rc.1`, `lin bench . --samples 5 --time 200ms`:

| Benchmark | Median | Throughput | B/op | allocs/op | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| `BenchEncodeCommandSet1KB` | 548.3 ns | 1.80 GB/s | 1.3 KB | 2 | allocating `String` encoder |
| `BenchEncodeCommandSet1KBInto` | **383.6 ns** | **2.58 GB/s** | **0 B** | **0** | **1.43×** faster, zero-alloc `EncodeInto` |
| `BenchDecodeBulk1KB` | 456.2 ns | 2.11 GB/s | 1.0 KB | 2 | boxed `Value` decoder |
| `BenchDecodeBulk1KBInto` | **201.7 ns** | **4.77 GB/s** | **0 B** | **0** | **2.26×** faster, zero-alloc `DecodeReplyInto` |
| `BenchDecodeLongLine1KB` | **630.0 ns** | **1.52 GB/s** | **0 B** | **0** | `@NoGC` 64-bit SWAR `\r\n` scan |
| `BenchRespClientProtocolDecode` | **552.8 ns** | **1.74 GB/s** | 1.0 KB | 2 | was `589.5 ns` (`1.63 GB/s`) in `0.2.6` |
| `BenchDecodeArray32Bulk` | 6.8 us | 33.4 MB/s | 2.0 KB | 46 | 32-element mixed array |
| `BenchClientGetInto1KB` | **39.2 us** | 24.9 MB/s | 2.8 KB | 12 | full loopback TCP round-trip |
| `BenchClientPipeline16xSet1KB` | **114.8 us** | **136.1 MB/s** | 26.7 KB | 282 | `7.2 us/op` (`WriteAllVectored` scatter-gather) |
| `BenchPoolWithClientPing` | **37.8 us** | - | 403 B | 13 | lock-reduced `Pool` loopback |

## Installation

Add `lin-community/redis` to your `lin.toml`:

```toml
[dependencies]
"lin-community/redis" = "0.2.7"
```

Requires Lin `>=0.22.0`. Dependencies: `lin-community/tls >=0.5.0`, `lin-community/smart-socket ^0.2.3`.

Then fetch and build:

```bash
lin fetch
lin build
```

## Quick Start

### Basic Client Usage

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

### RESP3, Authentication & Options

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

### TLS 1.3 Connection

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

> Existing plaintext callers stay compatible: the `tlsEnabled`, `rootCaPem`, and `serverName` fields all default to `false` / `""`, so `Options{...}` literals written before TLS support continue to compile and connect in plaintext. TLS handshake, certificate, and hostname verification failures return an error and close the socket; they never fall back to plaintext.

### Streaming RESP Codec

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

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
