# Architecture

## Topology
Software-enforced unicast chain: **B -> A -> C**. Node B only knows Node A's MAC. Node A forwards B's messages to Node C (the JSON carries `"via":"A"`). Node C only listens. All three share one Wi-Fi channel; there is no router, cloud, or shared password.

| Node | Zone | Reads | Controls |
|---|---|---|---|
| A | upstream | level (GPIO34) | pump relay (GPIO26) |
| B | downstream | level (GPIO34), leak (GPIO35) | servo valve (GPIO18) |
| C | gateway | temperature (GPIO34) | buzzer (GPIO25), USB serial |

## Messages
Every 2 s (`HB_MS`) a node sends a compact JSON heartbeat: node id `n`, zone `z`, sequence `s`, uptime `t`, level `lv`, plus `p` (pump), `lk` (leak), `v` (valve), state `st`. A and B heartbeat each other; A also heartbeats C.

## Resilience
Each node tracks the age of its peer's last heartbeat:

| Age | State | Effect |
|---|---|---|
| < 3 s | NORMAL | Normal control |
| >= 3 s, or leak | DEGRADED | Pump only runs on fresh data |
| >= 6 s | SAFE | Pump OFF (A), valve CLOSED (B) |

Leaving SAFE requires the peer to stay under 3 s for 10 s (`HOLD_MS`), which prevents flapping. Node C aggregates both zones into a system state and holds the buzzer on until things have been stable for 10 s.

## Control rules
- **Pump (A):** starts when upstream >= 70 % and downstream < 60 %; stops when upstream <= 40 % or downstream >= 80 %; always off in SAFE.
- **Valve (B):** closes when the channel level reaches 90 % (reopens at 70 %), on a leak, or in SAFE.

## Dashboard
Node C prints a human-readable status and a `DASH {json}` line each second over USB at 115200 baud. `dashboard/index.html` reads it with the Web Serial API (Chrome or Edge).
