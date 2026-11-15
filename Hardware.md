# Hardware

Three ESP32 dev boards (30-pin, ESP32 Dev Module). All three run the same helper code and differ only in their role.

| Node | Role | Parts |
|---|---|---|
| A | Upstream tank + pump | Water level sensor, 1-ch relay + pump |
| B | Downstream channel + valve | Water level sensor, leak sensor, servo valve |
| C | Gateway + alarm | Temperature sensor, active buzzer, USB serial to the dashboard |

## Pinout

| Pin | Node A | Node B | Node C |
|---|---|---|---|
| GPIO34 | Level sensor | Level sensor | Temperature sensor |
| GPIO35 | - | Leak sensor | - |
| GPIO26 | Pump relay | - | - |
| GPIO18 | - | Servo valve signal | - |
| GPIO25 | - | - | Buzzer |

GPIO34 and GPIO35 are input-only ADC1 pins, which keeps readings stable while Wi-Fi/ESP-NOW is active.

## Wiring notes
- Pump supply: + to relay COM, NO to pump +, pump - to supply -. Use a separate supply for the pump and share ground with the ESP32.
- The relay is driven active-HIGH and starts OFF at reset.
- Power the servo from 5 V (VIN), not from the 3V3 pin, and share ground.

Diagrams: [circuit](https://github.com/lfoliveira08/Flood-Overflow-Protection-A-Distributed-Resilient-Cyber-Physical-System/raw/main/docs/images/Project2_Circuit_Diagram.png), [physical layout](https://github.com/lfoliveira08/Flood-Overflow-Protection-A-Distributed-Resilient-Cyber-Physical-System/raw/main/docs/images/Project2_Physical_Layout.png).
Simulation: `simulation/circuit` (wiring of all three boards) and `simulation/logic` (single-board logic) for [Wokwi](https://wokwi.com).
