# Serialization Formats

**One-line summary:** The network only understands bytes — how you convert your objects to bytes and back is a hidden CPU and latency tax that compounds at scale.

## Why It Matters
Serialization is invisible until it isn't. At low traffic, JSON's overhead is irrelevant. At Discord's scale (millions of concurrent users), choosing JSON over Protobuf can mean 30% of your CPU budget is spent parsing strings that could be memory copies. The format isn't a minor implementation detail — it's an architectural decision about where your CPU time goes.

## How It Works

### The Problem: Objects Don't Travel
RAM stores data in a structured, typed format — integers as binary integers, structs as contiguous memory blocks. The network transmits a stream of bytes with no type information. You must:
1. **Serialize:** flatten your in-memory object into bytes
2. **Transmit** the bytes
3. **Deserialize:** reconstruct the object from bytes on the other side

The CPU cost of steps 1 and 3 is what varies dramatically between formats.

---

## JSON — Human-Readable, CPU-Hostile

JSON is the default for most REST APIs. It's readable, debuggable, and universally supported. But from a CPU perspective:

```json
{"id": 42, "tags": ["admin", "user"]}
```

To parse this, the CPU must:
1. Scan character by character looking for quote marks, colons, brackets
2. Find the string `"id"` — allocate memory for it
3. Find the string `"42"` — then run a string-to-integer parsing routine to convert it to a binary integer
4. Scan for the `[` — don't know the array size, must keep scanning until `]`
5. Allocate new strings for each array element

Every parse creates new objects in memory → garbage collector has to clean them up → in Java, Go, Python: GC pressure shows up as P99 spikes.

In a high-traffic service, your CPU is spending a significant fraction of its time on string manipulation that has nothing to do with your business logic.

---

## Protobuf — Binary, Schema-Based

Protocol Buffers (Protobuf), used by gRPC, assigns field numbers to fields in a schema file:

```proto
message User {
  int32 id = 1;        // field number 1
  repeated string tags = 2;  // field number 2
}
```

On the wire, instead of the string `"id"`, you send: a single byte saying "field 1 is coming, it's a 4-byte integer," then the 4 bytes of the integer. No quotes, no string-to-int conversion, no key scanning.

The CPU doesn't parse — it **copies bytes directly into a register**.

**Tradeoffs:**
- Schema required — both sides must have the `.proto` file
- Binary is not human-readable — harder to debug with just `curl`
- Schema evolution requires care (adding/removing fields needs backward compatibility rules)
- Significantly smaller payloads (~3-10x smaller than equivalent JSON)

---

## FlatBuffers — Zero-Copy

FlatBuffers (used in game development, Netflix, some high-frequency finance systems) takes binary further.

In Protobuf, you still deserialize — you copy bytes from the network buffer into a new in-memory object. In FlatBuffers, the data is structured on the wire in the **exact same layout** it would have in RAM. You just map the network buffer to a pointer and start reading directly.

**No deserialization step at all.**

This is called **zero-copy deserialization** — the bytes arrive at your network card, the OS maps that buffer into your application's memory space, and you're already done. No parse, no object creation, no GC pressure.

Used when:
- You're moving very large datasets (Apache Arrow does this for analytics — entire dataframes arrive ready to use as NumPy arrays)
- Latency is critical at the microsecond level (games, trading systems)
- The deserialization cost would otherwise dominate CPU usage

---

## HTTP/2 + gRPC: Multiplexing the Connection

The Discord example from the video illustrates how gRPC solves two problems at once:

1. **Binary serialization (Protobuf)** — eliminates string parsing overhead
2. **HTTP/2 multiplexing** — one TCP connection carries many parallel request/response streams

Without HTTP/2: 50 concurrent messages between services = either 50 TCP connections (50x handshake tax) or 50 sequential requests on one connection (HOL blocking).

With HTTP/2: 50 streams on one connection, multiplexed. Pay the TCP + TLS handshake once, then all 50 fly in parallel. This is the same principle as connection pooling from [[network_communication_tax]], but formalized into the protocol.

---

## The Format Decision Tree

| Context | Recommended format | Why |
|---|---|---|
| Public APIs, browser clients | JSON | Universally supported, debuggable |
| Internal service-to-service | Protobuf/gRPC | Binary efficiency, schema enforcement |
| High-throughput analytics pipelines | Apache Arrow / Parquet | Zero-copy, columnar for query efficiency |
| Real-time games / trading | FlatBuffers | Zero-copy + microsecond latency |
| Logs / events (write-heavy, rarely read) | MessagePack or JSON | Depends on read/query requirements |

---

## Common Mistakes

- **Using JSON for internal microservice communication.** Nobody is reading those payloads in a browser. You're paying the parsing tax with no benefit. Switch to Protobuf.
- **Ignoring schema evolution rules in Protobuf.** Changing a field number or removing a required field without a plan breaks older clients. Always add new fields, never remove or renumber.
- **"Binary is premature optimization."** It's not at scale. When 30% of your CPU is spent parsing strings, that's not premature — that's the bottleneck (see [[amdahls_law]]).
- **Treating deserialization as free.** Every JSON parse creates objects in memory → GC pressure. At high RPS, GC pauses show up in P99 spikes even if your business logic is perfectly fast.

## Connections
- [[network_communication_tax]] — serialization is one layer of the full network tax
- [[amdahls_law]] — GC pressure from JSON parsing can become the serial bottleneck
- [[four_golden_signals]] — CPU saturation from parsing shows up in the saturation signal
- [[percentiles_and_distributions]] — GC pauses from JSON overhead manifest as P99 spikes

## Open Questions
- gRPC requires Protobuf schemas to be shared across services. How do large companies manage schema registries at scale (e.g., keeping `.proto` files consistent across 500 services)?
- Apache Arrow / Parquet are zero-copy for reads. What about writes — is there a zero-copy write path, or do you still serialize when producing data?
- How does MessagePack compare to Protobuf for cases where you want binary but don't want to maintain a schema?
