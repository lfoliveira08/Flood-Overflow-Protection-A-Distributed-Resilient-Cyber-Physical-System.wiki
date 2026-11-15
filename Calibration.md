# Calibration

Each sketch has a calibration block at the top:

```cpp
const int LEVEL_DRY = 0, LEVEL_WET = 2500;   // level sensors (A and B)
const int LEAK_DRY  = 0, LEAK_WET  = 2500;   // leak sensor (B)
const int LEAK_THRESHOLD_PCT = 30;
```

1. Flash the node and open Serial Monitor at 115200 baud.
2. Read the raw ADC value (0-4095) with the sensor dry, then with it covered to the maximum level.
3. Put those values in `*_DRY` / `*_WET`. Each board and sensor differs, so calibrate every node separately (Node A and Node B use different `LEVEL_WET` values).
4. Reflash and check that the reported percentage goes from 0 to 100.

## Control thresholds

| Constant | Default | Meaning |
|---|---|---|
| `PUMP_ON_UP` | 70 % | Pump may start when upstream level is at or above this |
| `PUMP_OFF_UP` | 40 % | Pump stops when upstream level falls to this |
| `PUMP_ON_DOWN` | 60 % | Pump only starts while downstream level is below this |
| `PUMP_OFF_DOWN` | 80 % | Pump stops when downstream level reaches this |
| `GATE_CLOSE_PCT` / `GATE_REOPEN_PCT` | 90 % / 70 % | Node B closes the valve when the channel is full, reopens with hysteresis |

## Timing

| Constant | Default | Meaning |
|---|---|---|
| `HB_MS` | 2 s | Heartbeat interval |
| `WARN_MS` | 3 s | Heartbeat late: DEGRADED |
| `LOST_MS` | 6 s | Peer lost: SAFE (pump off, valve closed) |
| `HOLD_MS` | 10 s | Peer must stay stable this long before leaving SAFE |
