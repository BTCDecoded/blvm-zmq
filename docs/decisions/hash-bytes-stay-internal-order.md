# hash-bytes-stay-internal-order

Status: current
Symbols: `publish_hashblock`; `publish_hashtx`; `publish_sequence`

## Choice

Hash payloads are the 32 internal digest bytes. The module does not reverse them into RPC display order.

## Because

`Hash` is `[u8; 32]`. `publish_hashblock` and `publish_hashtx` send `block_hash.as_slice()` and `tx_hash.as_slice()`. `publish_sequence` appends the same `tx_hash` bytes after the flag. The loopback test asserts the `hashblock` body equals the hash array the publisher was given. Node RPC hex and Bitcoin Core ZMQ reverse those bytes before they leave the process. This module does not.

A later agent that reversed the 32 bytes to match Core ZMQ or RPC hex would break a subscriber that compares the body to the event hash. A later agent that reversed only `hashblock` would make `hashtx` and `sequence` disagree with it. The body is the internal digest.

## Rejected

Reversing hash bytes to Core ZMQ display order. Reversing only the `hashblock` topic. Hex-encoding the hash instead of sending 32 raw bytes.

## Falsify

A `hashblock`, `hashtx`, or `sequence` hash body is the reverse of the event hash.

## Anchors

`publish_hashblock`, `publish_hashtx`, and `publish_sequence` in `src/publisher.rs`.
`publishes_hashblock_on_loopback` in `src/publisher.rs`.
