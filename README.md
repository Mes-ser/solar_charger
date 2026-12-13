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

All project-specific symbols, footprints and 3D models are in this repository. The rest comes from the standard KiCad 10 libraries.

`My_Symbols` also holds parts prepared for a future integrated board (MAX17048, XIAO nRF52840 with Wio-SX1262, BHC-18650-1P battery holder). They are not used on this board and have not been tested on a real PCB. The XIAO and battery holder 3D models are simplified.

## Third-party files

- `lib/Seeed_Studio_XIAO_Series.kicad_sym`, `lib/footprints.pretty/XIAO-nRF52840-DIP.kicad_mod` and `lib/footprints.pretty/XIAO-nRF52840-SMD.kicad_mod` come from the Seeed Studio [OPL_Kicad_Library](https://github.com/Seeed-Studio/OPL_Kicad_Library), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- `lib/footprints.pretty/MAX17048_TDFN-8.kicad_mod` is a modified copy of a footprint from the [KiCad libraries](https://www.kicad.org/libraries/license/), licensed under CC BY-SA 4.0 with the KiCad design exception. The name and the 3D model link were changed.
