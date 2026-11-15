# Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `ESP-NOW init failed` | Reset the board; make sure no other Wi-Fi mode is forced on. |
| Nodes never see each other | MAC addresses in the sketches do not match your boards. Read each board's MAC from the boot printout and update `MAC_A`, `MAC_B`, `MAC_C` in all three sketches. |
| Still no messages | All nodes must use the same `WIFI_CHANNEL`. |
| Node stuck in SAFE | The peer heartbeat is missing. It leaves SAFE only after the peer has been stable for `HOLD_MS`. |
| Pump never starts | Pump needs upstream level >= `PUMP_ON_UP`, downstream level < `PUMP_ON_DOWN`, and state not SAFE. |
| Level always 0 % or 100 % | Recalibrate `LEVEL_DRY` / `LEVEL_WET`, see [Calibration](Calibration). |
| Dashboard cannot connect | Use Chrome or Edge, close the Arduino Serial Monitor first (one program per USB port). |
| Compile error about `esp_now_recv_info_t` | Old ESP32 core; the sketches support both core v2 and v3, update the core. |
