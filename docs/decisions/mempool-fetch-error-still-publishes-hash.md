# mempool-fetch-error-still-publishes-hash

Status: current
Symbols: `on_mempool_added`; `get_mempool_transaction`; `publish_hashtx`; `publish_sequence`

## Choice

If `rawtx` is on and `get_mempool_transaction` returns `Err`, the module still publishes `hashtx` and `sequence` for that add. It does not publish `rawtx`.

## Because

The mempool add already happened. `Ok(None)` already publishes hash and sequence when the body is gone. A fetch error is the same missing body: there is no transaction to serialize. Returning without `hashtx` or `sequence` would drop the add notification. Publishing an empty `rawtx` would send a payload no decoder expects.

## Rejected

Skipping `hashtx` and `sequence` when the mempool fetch returns `Err`. Publishing an empty `rawtx` body. Treating the fetch error as a handler failure.

## Falsify

`on_mempool_added` returns without `hashtx` or `sequence` after `get_mempool_transaction` returns `Err`, or it publishes `rawtx` on that path.

## Anchors

`on_mempool_added` in `src/module.rs`.
