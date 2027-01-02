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

## Recent Changes (`0.2.10`)

- Added permanent golden regression, security, and fault-injection tests (`src/redis_s_fault_test.lin`) covering truncated/malformed RESP2 & RESP3 frames, `I64` overflow boundaries, nesting-depth and 512 MiB bulk allocation limits, `MOVED`/`ASK`/`CLUSTERDOWN`/`LOADING`/`READONLY`/`NOSCRIPT` server error propagation, live loopback mid-frame disconnect eviction & pool reconnect recovery, and concurrent `--race`/`--ubsan` stress.
- Refreshed `smart-socket` dependency lock to `0.2.10` on Lin `0.22.0` GA and verified full CI gate coverage (`--include-tests`, `--opt speed`, `--race`, and `--ubsan`).

## Performance Benchmarks

Measured on `aarch64-macos`, Lin `0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Throughput | B/op | allocs/op | Notes |
| --- | ---: | ---: | ---: | ---: | --- |
| `BenchEncodeCommandSet1KB` | 450.8 ns | 2.19 GB/s | 1.3 KB | 2 | allocating `String` encoder |
| `BenchEncodeCommandSet1KBInto` | **204.0 ns** | **4.84 GB/s** | **0 B** | **0** | **2.21×** faster, zero-alloc `EncodeInto` |
| `BenchDecodeBulk1KB` | 422.3 ns | 2.28 GB/s | 1.0 KB | 2 | boxed `Value` decoder |
| `BenchDecodeBulk1KBInto` | **185.3 ns** | **5.19 GB/s** | **0 B** | **0** | **2.28×** faster, zero-alloc `DecodeReplyInto` |
| `BenchDecodeLongLine1KB` | **580.9 ns** | **1.65 GB/s** | **0 B** | **0** | `@NoGC` 64-bit SWAR `\r\n` scan |
| `BenchRespClientProtocolDecode` | 1.4 us | 721.5 MB/s | 1.0 KB | 2 | `smart-socket` `ReadBuffer` decoder |
| `BenchDecodeArray32Bulk` | 6.8 us | 33.3 MB/s | 2.0 KB | 46 | 32-element mixed array |
| `BenchTransportPlainRoundTrip1KB` | 34.2 us | 57.2 MB/s | **0 B** | **0** | raw TCP loopback 1 KiB round-trip |
| `BenchClientGetInto1KB` | 50.6 us | 19.3 MB/s | 2.4 KB | 10 | full loopback TCP round-trip |
| `BenchClientPipeline16xSet1KB` | 129.4 us | 120.8 MB/s | 23.7 KB | 225 | `WriteAllVectored` scatter-gather |
| `BenchPoolWithClientPing` | 52.2 us | - | 843 B | 16 | lock-reduced `Pool` loopback |

## 60s Concurrent Stress & Fault-Injection Summary

Measured on `aarch64-macos` (`Lin 0.22.0 --opt speed`) across `8` concurrent `spawn` workers (`6` pooled loopback pipeline + `GetInto` workers, `2` RESP3 codec + malformed-frame workers) for `62.2 s` (`62.50 s` wall):

- **Throughput & volume**: `24,127,178` total ops (`387,921 ops/s`, `13.48 GiB` / `~221 MiB/s`), including `568,370` 10-command loopback pipelines (`5,683,700` commands, `p50 = 122 us`, `p95 = 603 us`), `568,370` `GetInto` reads, `11,854,696` RESP3 frames, and `8,200,828` `MOVED`/`ASK`/`NOSCRIPT`/`CLUSTERDOWN` error frames.
- **Fault injection & recovery**: `6,019,962 / 6,019,962` truncated/malformed/overflow/bomb frames rejected cleanly; `225 / 225` forced mid-frame TCP disconnects evicted from `Pool` and transparently recovered (`231` total TCP connections, `0` unexpected errors).
- **Memory & scope**: Peak RSS `37.47 MiB` (`0` page faults, `0` swaps). Note: this is a local `62.2 s` `aarch64-macos` stress run; a 24-hour `x86_64-linux` soak test has not been run.

## Installation

Add `lin-community/redis` to your `lin.toml`:

```toml
[dependencies]
"lin-community/redis" = "0.2.10"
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
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

## License

[Apache-2.0](LICENSE)
