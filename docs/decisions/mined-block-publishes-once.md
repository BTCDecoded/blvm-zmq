# mined-block-publishes-once

Status: current
Symbols: `last_block`; `on_new_block`; `NewBlock`; `BlockMined`

## Choice

`on_new_block` publishes a connected hash once. If `NewBlock` and `BlockMined` both arrive for the same tip, the second event is dropped.

## Because

The handler subscribes to both `NewBlock` and `BlockMined`. The built-in miner publishes `NewBlock` and then `BlockMined` after a successful connect. `last_block` stores the last published hash. A second event with that same hash returns before `publish_hashblock` or `get_block`. A later hash replaces the stored value, so a reorg back to an earlier tip can publish again. The test `subscribes_to_peer_and_mined_block_events` checks that both event types are registered.

A later agent that dropped `last_block` would emit two `hashblock` and two `rawblock` notifications for one mined tip. A later agent that subscribed only to `NewBlock` would miss a `BlockMined` path that does not also emit `NewBlock`. Both subscriptions stay, and the duplicate hash is skipped.

## Rejected

Publishing every `NewBlock` and every `BlockMined`. Subscribing only to `NewBlock`. Remembering every published hash instead of the last one.

## Falsify

The same tip hash is published twice because both `NewBlock` and `BlockMined` arrived, or `on_new_block` no longer handles `BlockMined`.

## Anchors

`on_new_block` and `last_block` in `src/module.rs`.
`subscribes_to_peer_and_mined_block_events` in `src/module.rs`.
