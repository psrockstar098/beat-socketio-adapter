# Benchmarks — beat-socketio-adapter vs @socket.io/redis-adapter

Quiet GitHub CI host, 2026-12-14. Run:
https://github.com/psrockstar098/beat-erlang/actions/runs/49359893720
(4 vCPU, 15,702 MB RAM, Node v22.23.5, Redis 7.0.15, socket.io 4.8.4,
`@socket.io/redis-adapter` 8.3.0). Ratios are within-run only; absolute
numbers are this runner's, not a general claim.

Method: same app, same load, both adapters, interleaved A/B (3 reps
each, order alternated), medians reported, delivery % is the worst rep.
3 nodes, 1000 clients, 100 B payload, 5 s phases. Fanout phases are
usually Socket.IO app-CPU-bound (per-client encode); small-room phases
are broker/adapter-bound.

Correctness: 8 pass / 0 fail, both adapters, same assertions
(`test/adapter.test.mjs`): cross-node room broadcast exactly-once
(including `except` and a binary payload), `broadcastWithAck`,
`fetchSockets`, remote `socketsJoin` / `socketsLeave` /
`disconnectSockets`, `serverSideEmit` with ack, plus BEAT-only
`serverCount`/`presence()` after node close and broker SIGKILL +
restart auto-reconnect. Node-kill mid-broadcast: survivors keep
receiving, 0 duplicates, `serverCount` → 2, both adapters.

| phase | BEAT deliv/s | Redis deliv/s | ratio | BEAT p50/p99 ms | Redis p50/p99 ms | delivery% min (B/R) | dups (B/R) | broker RSS MB (B/R) |
|---|---|---|---|---|---|---|---|---|
| fanout 3n/1000c 10 bcast/s | 94,468 | 95,800 | 0.99x | 5/30 | 5/50 | 100/100 | 0/0 | 6.7/13.4 |
| fanout 3n/1000c 25 bcast/s | 97,600 | 97,741 | 1.00x | 5/10 | 5/10 | 100/100 | 0/0 | 6.8/13.4 |
| fanout 3n/1000c 50 bcast/s | 97,025 | 97,843 | 0.99x | 5/10 | 5/10 | 100/100 | 0/0 | 6.8/13.4 |
| fanout 1n/1000c 25 bcast/s | 93,725 | 94,781 | 0.99x | 5/15 | 5/20 | 100/100 | 0/0 | 8.4/13.6 |
| small room 12c 500/s | 5,727 | 5,855 | 0.98x | 1/3 | 1/2 | 100/100 | 0/0 | 7.1/13.4 |
| small room 12c 2,000/s | 22,585 | 23,204 | 0.97x | 2/2 | 1/2 | 100/100 | 0/0 | 7.3/13.5 |
| small room 12c 5,000/s | 56,966 | 58,022 | 0.98x | 2/3 | 2/3 | 100/100 | 0/0 | 8.4/13.5 |
| ack latency, full room (1000) | — | — | lost | 38.39/67.99 | 33.41/54.26 | — | — | — |
| ack latency, small room (12) | — | — | won | 0.88/3.69 | 0.97/4.71 | — | — | — |
| reconnect storm, 1000 clients | 625 ms wall | 620 ms wall | parity | — | — | — | — | — |

Burst push (BEAT, 3 subscriber processes, 50,000 publishes × 100 B
pipelined): delivered 150,000/150,000, gaps 0, subscribers closed 0,
981 ms total.

Broker-path (same-process subscribers, 50,000 publishes × 100 B):

| broker | publish-accept/s | deliveries/s | delivered |
|---|---|---|---|
| BEAT | 322,581 (1.69x) | 731,707 (1.53x) | 150,000/150,000 |
| Redis | 190,840 | 479,233 | 150,000/150,000 |

Reading: Socket.IO-level fanout is app-bound parity; the broker itself
publishes faster and uses about half the memory; full-room ack latency
and small-room throughput are losses. Reproduce with `npm test` and the
`bench/` scripts (see README).
