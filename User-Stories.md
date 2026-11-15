# User Stories

Status: **Done** = implemented in the current firmware. **Open** = tracked as a [GitHub issue](https://github.com/lfoliveira08/Flood-Overflow-Protection-A-Distributed-Resilient-Cyber-Physical-System/issues).

## Implemented

| # | Story | Acceptance criteria | Status |
|---|---|---|---|
| 1 | As an **operator**, I want the upstream pump to start and stop automatically so the tank never overflows. | Pump on at upstream >= 70 % and downstream < 60 %; off at upstream <= 40 % or downstream >= 80 %. | Done |
| 2 | As an **operator**, I want the downstream gate to close when the channel is full so water does not spill. | Valve closes at 90 %, reopens at 70 %. | Done |
| 3 | As a **site owner**, I want a leak to close the valve and raise an alarm. | Leak >= 30 % closes the valve and node C buzzes. | Done |
| 4 | As a **site owner**, I want the system to fail safe when a node stops responding. | No heartbeat for 6 s: pump off, valve closed, node C marks the zone LOST. | Done |
| 5 | As an **operator**, I want the system to recover only when the link is truly stable. | Return to NORMAL after 10 s of fresh heartbeats; buzzer holds 10 s. | Done |
| 6 | As an **operator**, I want to see every zone live in one place. | Dashboard shows state, levels, pump, valve, leak, heartbeat age, and event log over USB. | Done |
| 7 | As an **engineer**, I want nodes to reach the gateway without a router. | B reaches C through A over ESP-NOW (`"via":"A"`). | Done |

## Open
See the issue tracker for the backlog: encrypted links, MAC configuration without reflashing, a redundant path from B to C, an event log export in the dashboard, and automated tests for the state machine.
