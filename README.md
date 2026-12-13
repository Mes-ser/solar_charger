# Solar charger (BQ25185)

Small solar charger board for a single Li-ion cell, based on the TI BQ25185 linear charger with power path.

![Board](docs/board.png)

- Input: 6 V solar panel, with a Schottky diode (SS24) and a TVS diode (SMAJ12A)
- Battery: one Li-ion cell, charged to 4.2 V
- Charge current: about 0.83 A (set by R2)
- Size: 20.2 x 39.8 mm
- Designed in KiCad 10

## Connectors

| Connector | Pin 1 | Pin 2 |
|---|---|---|
| J1 solar panel | GND | Panel + |
| J2 battery | GND | Battery + |
| J3 NTC thermistor | GND | TS |

J2 and J3 are the same type of connector (JST PH, 2 pins). Do not swap them.

### J4: system and control

| Pin | Name | Description |
|---|---|---|
| 1 | GND | Ground |
| 2 | SYS | Power output to the load |
| 3 | NCE | Charge enable, active low. R3 pulls it low, so charging is on by default |
| 4 | STAT1 | Status, open drain, needs a pull-up |
| 5 | STAT2 | Status, open drain, needs a pull-up |

| STAT1 | STAT2 | State |
|---|---|---|
| High | High | Charge complete, sleep mode or charging disabled |
| High | Low | Charging |
| Low | High | Recoverable fault (input overvoltage, temperature, SYS short) |
| Low | Low | Latched fault (ILIM/ISET short, battery overcurrent, safety timer) |

## Resistor settings

| Part | Value | Function |
|---|---|---|
| R1 | 13 k | Input current limit 1100 mA, battery voltage 4.2 V |
| R2 | 360 R, 1 % | Charge current: I = 300 / R2 = 0.83 A |
| R3 | 100 k | Pull-down on NCE |
| R4 | 10 k, 1 % | Replaces the NTC. **Fit it only when no NTC is connected to J3** |

With R4 fitted, the battery temperature is not monitored.

## Libraries

Project-specific symbols and footprints are in this repository. The rest, including 3D models, comes from the standard KiCad 10 libraries.
