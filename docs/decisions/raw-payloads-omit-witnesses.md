# raw-payloads-omit-witnesses

Status: current
Symbols: `publish_rawblock`; `publish_rawtx`; `serialize_block_witnesses`; `serialize_tx`

## Choice

`rawblock` and `rawtx` publish stripped Bitcoin wire bytes. They do not include witness stacks.

## Because

`on_new_block` loads the body with `get_block`, which returns a `Block` and no witness vector. `publish_rawblock` then calls `serialize_block_witnesses(block, &[])`. An empty witness slice makes that helper emit legacy serialization. `on_mempool_added` loads the transaction with `get_mempool_transaction`, which returns a `Transaction` and no stacks. `publish_rawtx` calls `serialize_tx`, the non-witness encoding. The node also has `get_block_and_witnesses`, and the mempool stores stacks beside the transaction, but this module does not read either.

A later agent that treated the crate README's "Bitcoin-compatible" line as Core's witness `rawblock` / `rawtx` would switch those calls and change every segwit payload. A later agent that passed an empty slice thinking it still meant "include witnesses if present" would keep the stripped body. The published bytes are the stripped encoding.

## Rejected

Calling `get_block_and_witnesses` and serializing `rawblock` with witness stacks. Serializing `rawtx` with `serialize_tx_with_witness`. Fetching mempool witnesses through a new node API for this module.

## Falsify

`publish_rawblock` serializes a non-empty witness slice, or `publish_rawtx` calls `serialize_tx_with_witness`.

## Anchors

`publish_rawblock` and `publish_rawtx` in `src/publisher.rs`.
`on_new_block` and `on_mempool_added` in `src/module.rs`.
`serialize_block_witnesses` and `serialize_tx` in `blvm-protocol`.
