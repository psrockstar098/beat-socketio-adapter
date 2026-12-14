# beat-socketio-adapter

A Socket.IO cluster adapter backed by [BEAT](https://github.com/psrockstar098/BEAT)
(a small Zig KV/pubsub server) instead of Redis. Drop-in replacement for
`@socket.io/redis-adapter` for the standard multi-node features, with the
same known limits as the Redis adapter (see below).

Community adapter — not maintained by the Socket.IO team.

## Install

```bash
npm install github:psrockstar098/beat-socketio-adapter
```

You also need a running BEAT server. See the
[BEAT repo](https://github.com/psrockstar098/BEAT) for the binary.

## Usage

```js
import { Server } from "socket.io";
import { createAdapter } from "beat-socketio-adapter";

const io = new Server(httpServer);
io.adapter(createAdapter({ addr: "127.0.0.1:5555" }));
```

## How it works

Cluster semantics come from `socket.io-adapter`'s
`ClusterAdapterWithHeartbeat` — the same base class other community
adapters use. This package only moves bytes over one BEAT connection
per namespace (the `beat-js` v2 client is vendored in `vendor/beat-js`):

- broadcasts → BEAT `PUBLISH <key>#<nsp>#`
- inter-server responses → `PUBLISH <key>-response#<nsp>#<uid>#`
  (only the requesting node receives them)
- presence → BEAT set `<key>:presence#<nsp>`, member = node uid,
  refreshed with a TTL, so a killed node disappears on its own
- payloads are msgpack; BEAT frames are binary, so binary Socket.IO
  payloads survive with no base64 tax

Implemented: `broadcast`, `broadcastWithAck`, `fetchSockets`,
`serverSideEmit` (with ack), `socketsJoin` / `socketsLeave`,
`disconnectSockets`, heartbeat `serverCount()`, rooms, `except`,
binary payloads.

## Options

| option | meaning |
|---|---|
| `addr` / `host` / `port` | BEAT server address |
| `key` | channel prefix (default `"socket.io"`) |
| `heartbeatInterval` / `heartbeatTimeout` | cluster heartbeat |
| `presence` / `presenceTtlMs` | TTL presence set (default on) |
| `awaitPublish` | await the broker ack = backpressure at one broker RTT (default off, Redis-adapter parity) |
| `publishPacing: { maxInFlight }` | bound unacked publishes |
| `onError` | error callback; errors are also counted in `stats` |
| `client` | a pre-connected beat-js v2 client |

Extra API: `ready()` (connected + subscribed), `presence()` (node uids
alive, TTL-based), `stats` (`published` / `publishErrors` / `received` /
`decodeErrors` / `responses` / `gaps` / `gapLost` — errors are counted
and reported via `onError`, never silently dropped), plus the standard
`serverCount()`.

## Measured results (honest, including the losses)

Quiet GitHub CI host, 2026-12-14, run
[49359893720](https://github.com/psrockstar098/beat-erlang/actions/runs/49359893720)
(4 vCPU, ~15.7 GB, Node 22, Redis 7.0.15, socket.io 4.8.4,
`@socket.io/redis-adapter` 8.3.0). Same app, same load, interleaved A/B,
medians. Full table and method: [BENCHMARKS.md](BENCHMARKS.md).

- Correctness: **8/8 tests pass for both adapters**, same assertions
  (3 nodes, real brokers).
- Fanout (3 nodes, 1000 clients): **parity** — ~97k deliveries/s both
  sides (0.99–1.00x), 100% delivery, 0 duplicates. This phase is
  Socket.IO app-CPU-bound, not broker-bound.
- Broker RSS: **about half** — 6.7–8.4 MB vs 13.4–13.6 MB.
- Broker-path publish: **1.69x** publish-accept (322,581 vs 190,840/s),
  **1.53x** deliveries (731,707 vs 479,233/s).
- Burst: 150,000/150,000 delivered, 0 gaps.
- Lost: full-room ack p50 **38.4 vs 33.4 ms**; small-room throughput
  0.97–0.98x. Won small-room ack p50 (0.88 vs 0.97 ms). Reconnect
  parity (625 vs 620 ms).

So: same Socket.IO-level throughput, half the broker memory, faster
broker publish path, slower full-room acks. Not a blanket win.

## Limits

- **Sticky sessions are still required** for the polling transport,
  same as every Socket.IO cluster adapter.
- **No connection-state-recovery offsets** — BEAT publish replies with
  a receiver count, not a stream offset. Same limit as the Redis
  adapter; use the Postgres/MongoDB adapters if you need recovery.
- One BEAT connection per namespace; namespaces do not share.
- Slow-consumer overflow: BEAT buffers 16 MiB per connection within a
  256 MiB global push budget; on overflow it queues a GAP marker before
  closing, so loss is visible and countable (`stats.gaps` / `gapLost`,
  `onError`) rather than silent, and the adapter reconnects. A
  subscriber lagging past the budget still loses pushes until
  reconnect. `publishPacing` gives a tighter bound.
- BEAT is a young, single-binary server (no clustering/HA claimed
  here). If the broker dies, cross-node broadcast stops until it
  restarts and adapters reconnect (tested). Redis has the mature HA
  ecosystem; this adapter does not change that.
- Versions tested: socket.io 4.8.4, `@socket.io/redis-adapter` 8.3.0,
  redis client 4.7.1, Node ≥ 18.

## Develop

```bash
npm install
# BEAT server on PATH (or BEAT_BIN=/path/to/beat-zig) + redis-server:
npm test                                   # correctness, both adapters
node bench/run.mjs --adapter beat          # full bench, one adapter
node bench/run.mjs --adapter redis
node bench/push-probe-separate.mjs         # 50k burst, 3 sub processes
node bench/broker-pub.mjs                  # broker-path, both brokers
```

## License

MIT
