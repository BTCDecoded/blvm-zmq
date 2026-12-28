# sequence-body-is-flag-then-hash

Status: current
Symbols: `publish_sequence`; `on_mempool_added`; `on_mempool_removed`

## Choice

The `sequence` body is 33 bytes: `0x01` for a mempool add or `0x02` for a removal, then the 32-byte transaction hash. It is not Bitcoin Core's hash-plus-label frame.

## Because

`publish_sequence` allocates 33 bytes, pushes `0x01` when `is_mempool_entry` is true and `0x02` otherwise, then appends `tx_hash`. `on_mempool_added` calls it with `true`. `on_mempool_removed` calls it with `false`. Removal publishes `sequence` only. The per-socket counter stays in the third ZMQ frame. The `AtomicU32` on `ZmqPublisher` is incremented for the debug log and is not written into the body.

A later agent that copied Core's `sequence` layout would put the reversed hash first, then `A` or `R`, then an 8-byte mempool sequence. A later agent that put the socket counter in the body would duplicate the third frame. The body is the flag byte and the internal hash.

## Rejected

Core's `C` / `D` / `R` / `A` sequence frame. Putting the hash before the flag. Writing the publisher `AtomicU32` into the 33-byte body.

## Falsify

A `sequence` body is not 33 bytes, does not start with `0x01` or `0x02`, or carries Core's label-after-hash layout.

## Anchors

`publish_sequence` in `src/publisher.rs`.
`on_mempool_added` and `on_mempool_removed` in `src/module.rs`.
