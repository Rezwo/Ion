# Ion

A typed networking and binary-serialization library for Roblox, written in Luau.

Ion defines packets from schemas, serializes arguments into buffers, and transports them through Roblox remote events. The implementation is designed around explicit packet definitions and typed serializers rather than sending arbitrary tables for every message.

## Features

- **Schema-driven packets** with serializers for supported value types.
- **Buffer-based serialization** using Roblox's buffer API.
- **Reliable and unreliable transport options** using RemoteEvent and UnreliableRemoteEvent.
- **Optional compression** using Roblox's EncodingService and Zstandard.
- **Schema and packet version checks** in the packet header.
- **Middleware hooks** before sending and after receiving.
- **Rate limiting** for inbound server traffic.
- **Client readiness handling** and a bounded queue for reliable packets while clients are not ready.
- **Performance instrumentation** for serialization and deserialization.
- **Explicit size and collection limits** to constrain malformed or unexpectedly large payloads.

## Packet model

A packet definition combines a namespace, a schema, and optional configuration. The schema determines how each argument is written to and read from a buffer. Packet objects expose server/client send and listen operations, with methods for targeted and broadcast delivery on the server.

The source exports typed packet interfaces and serializer types. See `Ion.luau` for the current definition and exact API.

## Configuration concepts

The implementation includes options for:

| Option | Purpose |
|---|---|
| `Unreliable` | Use unreliable transport where packet loss is acceptable |
| `Compress` | Enable payload compression |
| `CompressionThreshold` | Minimum payload size before compression |
| `SchemaVersion` | Detect incompatible packet schemas |
| `RemoteTimeout` | Bound client waiting for the remote |
| `RateLimit` | Configure request count and time window |
| `Middleware` | Transform, reject, or observe packet traffic |

Use unreliable delivery only for data that can tolerate loss and reordering. Important state changes should use reliable delivery or an application-level recovery mechanism.

## Safety and operational limits

Ion includes checks for packet version, packet identity, schema version, buffer bounds, payload sizes, decompression failures, and rate limits. These checks are important because network input must be treated as untrusted.

The current implementation also has explicit limits for packet sizes, buffer sizes, collection sizes, strings, and queued packets. Review and tune these limits for your game's traffic patterns.

## Technology

- Luau with strict typing
- Roblox buffer API
- RemoteEvent / UnreliableRemoteEvent
- EncodingService compression

## Status

Ion is a compact, actively developed networking implementation. Its README describes the source as it exists today; compatibility, throughput, and behaviour under real network conditions should be measured in the target experience before production use.

## Repository

[Source code](https://github.com/Rezwo/Ion)
