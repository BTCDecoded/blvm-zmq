# Decisions

| Slug | Choice | Symbols |
|------|--------|---------|
| raw-payloads-omit-witnesses | `rawblock` and `rawtx` publish stripped wire bytes | `publish_rawblock`; `publish_rawtx`; `serialize_block_witnesses`; `serialize_tx` |
| hash-bytes-stay-internal-order | Hash payloads are the 32 internal digest bytes | `publish_hashblock`; `publish_hashtx`; `publish_sequence` |
| sequence-body-is-flag-then-hash | `sequence` is `0x01`/`0x02` then the 32-byte hash | `publish_sequence`; `on_mempool_added`; `on_mempool_removed` |
| mined-block-publishes-once | The same tip hash is published once when both block events fire | `last_block`; `on_new_block`; `NewBlock`; `BlockMined` |
| current-thread-runtime | The module binary uses a Tokio `current_thread` runtime | `main`; `current_thread` |
| missing-tx-still-publishes-hash | A gone mempool tx still gets `hashtx` and `sequence` | `on_mempool_added`; `get_mempool_transaction`; `publish_hashtx`; `publish_sequence` |
| mempool-fetch-error-still-publishes-hash | A mempool fetch error still gets `hashtx` and `sequence` | `on_mempool_added`; `get_mempool_transaction`; `publish_hashtx`; `publish_sequence` |
