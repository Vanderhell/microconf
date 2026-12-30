# Design

## Intentional Constraints

- fixed-memory C99 core
- caller-owned schema, context, data, and backend objects
- no heap allocation
- no automatic schema migration claims
- no hidden threading or locking

## Canonical Persistence

Each slot contains:

- magic
- storage format version
- user schema version
- schema fingerprint
- entry count
- canonical payload length
- generation sequence
- payload CRC32
- committed state marker

Version 2 retains a 32-byte header. The commit marker is at byte 18, byte 19 is reserved, and the complete little-endian payload CRC32 is at bytes 28–31. The marker is initially erased (`0xFF`) and is programmed to committed (`0xA5`) only after the record verifies, permitting a one-way NOR program transition. Earlier format versions are rejected rather than interpreting their overlapping fields as valid v2 data.

Payload encoding is deterministic by schema order:

- bool: one byte, `0` or `1`
- u16/u32/i32: documented little-endian
- float32: IEEE binary32 little-endian when enabled
- string: `u16` length plus bytes, no embedded NUL
- blob: exact field bytes

## Concurrency and Ownership

Separate contexts and separate backends are reentrant. Shared data, shared
context instances, and shared storage backends must be serialized by the caller.
