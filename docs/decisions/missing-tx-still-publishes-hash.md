# missing-tx-still-publishes-hash

Status: current
Symbols: `on_mempool_added`; `get_mempool_transaction`; `publish_hashtx`; `publish_sequence`

## Choice

If `rawtx` is on and `get_mempool_transaction` returns none, the module still publishes `hashtx` and `sequence` for that add. It does not publish `rawtx`.

## Because

`on_mempool_added` fetches the transaction only when `has_rawtx` is true. `Ok(Some(tx))` publishes `hashtx`, `rawtx`, and `sequence`. `Ok(None)` means the transaction left the pool before the fetch. The handler still calls `publish_hashtx` and `publish_sequence` with entry `true`. It skips `rawtx` because there is no body to serialize. When `rawtx` is off, the handler never fetches and still publishes `hashtx` and `sequence`.

A later agent that returned on `Ok(None)` would drop the add notification whenever the fetch lost the race with removal or block connect. A later agent that published `rawtx` with an empty body would send a payload no decoder expects. The hash and sequence still go out.

## Rejected

Skipping `hashtx` and `sequence` when the mempool fetch returns none. Publishing an empty `rawtx` body. Treating `Ok(None)` as a handler error.

## Falsify

`on_mempool_added` returns without `hashtx` or `sequence` after `get_mempool_transaction` returns `Ok(None)`, or it publishes `rawtx` on that path.

## Anchors

`on_mempool_added` in `src/module.rs`.
