# current-thread-runtime

Status: current
Symbols: `main`; `current_thread`

## Choice

The module binary runs on a Tokio `current_thread` runtime. It does not start the default multi-thread runtime.

## Because

`main` is `#[tokio::main(flavor = "current_thread")]`. The SDK module loop awaits each `on_event` before it takes the next event. Events that arrive during a handler wait until that handler returns. This process binds PUB sockets and publishes; it does not run a worker pool of its own. A multi-thread runtime would reserve a worker stack per host CPU for a loop that already handles one event at a time.

A later agent that dropped the flavor would start Tokio's default multi-thread runtime. A later agent that spawned a task per event would race `last_block` and the publisher mutex without changing the notification set. The runtime stays single-threaded.

## Rejected

The default multi-thread `#[tokio::main]`. Spawning one task per ZMQ event. A dedicated runtime thread per PUB socket.

## Falsify

`main` starts a multi-thread Tokio runtime, or event handlers run concurrently on worker threads.

## Anchors

`main` in `src/main.rs`.
