# 433 MHz BLE Radio Board

A battery-powered 433 MHz transceiver you control from your phone. An **ESP32-C3** talks to the phone over Bluetooth Low Energy and drives a **CC1101** sub-GHz radio through an SMA antenna. It runs from a 1-cell LiPo that charges over USB-C.

Designed in **KiCad 10**: 2-layer, 78 x 49 mm.

| Top | Bottom |
|---|---|
| ![Top render](docs/images/render-top.png) | ![Bottom render](docs/images/render-bottom.png) |

**[Spin the board in 3D](docs/433MHz-BLE-Radio.stl)** (GitHub's interactive STL viewer)

| | |
|---|---|
| **Status** | v1.0 design complete (schematic, layout, fab files). Not yet fabricated. |
| **Schematic** | [docs/schematic.pdf](docs/schematic.pdf) |
| **Fab files** | [fab/](fab/) (Gerbers + drill) |

## Features

- 433 MHz transmit and receive (CC1101 module, E07-M1101S)
- BLE control from a phone (ESP32-C3-MINI-1)
- USB-C: charging, power, and native USB serial/JTAG for programming and debug (no USB-UART chip)
- 1S LiPo charging (MCP73831, 500 mA) with load sharing, so the board runs while it charges
- Battery voltage monitoring on the ADC
- 50 ohm coplanar RF trace to an edge-mount SMA, with a pi-match footprint for tuning
- RESET and BOOT buttons, status LED, charge LED, UART debug header

## Block diagram

Power flows top to bottom: USB-C or battery > power path > 3.3 V LDO > ESP32 and radio.
Data flows left to right: phone > BLE > ESP32 > SPI > CC1101 > antenna.

## Key design decisions

**Load-sharing power path.** With USB plugged in, a Schottky diode (D2) feeds the system rail from VBUS while the MCP73831 charges the battery. When USB is removed, a 100k pull-down turns on a P-MOSFET (Q1) and the battery takes over. The charger never has to supply the load and the battery at the same time.

**LDO instead of a switching regulator.** An AP2112K-3.3 is simple, quiet (good next to a radio), and cheap. The tradeoff: with ~250 mV dropout, it can't hold 3.3 V once the battery drops below about 3.55 V. A buck-boost is the v2 fix.

**50 ohm RF trace.** The CC1101 antenna output runs to the SMA as a straight coplanar waveguide with ground, sized for 50 ohms on 1.6 mm FR-4, with a via fence on both sides and a solid ground plane underneath. A 0R + two DNP capacitors form a pi-network placeholder so the match can be tuned on the bench.

**Two antennas, opposite ends.** The 433 MHz SMA sits on one short edge and the ESP32's 2.4 GHz PCB antenna overhangs the other, with a copper keepout under it.

**Strapping pins left alone.** The radio uses IO3 to IO7 and IO10, none of which are strapping pins. IO2, IO8 and IO9 have pull-ups so the chip always boots correctly.

**USB ESD protection.** A USBLC6-2SC6 sits right at the connector on the D+/D- lines.

**Custom part.** The E07-M1101S radio module isn't in any KiCad library, so I drew its symbol and footprint from the datasheet's mechanical drawing (in `hardware/rayan_parts`).

## Pin map (ESP32-C3)

| Pin | Function |
|---|---|
| IO0 | VBAT_SENSE (ADC, 1:2 divider) |
| IO1 | Status LED |
| IO3 | CC1101 GDO0 |
| IO4 / IO5 / IO6 | SPI SCK / MISO / MOSI |
| IO7 | CC1101 CSN |
| IO10 | CC1101 GDO2 |
| IO9 | BOOT button (10k pull-up) |
| IO2, IO8 | Strapping, 10k pull-ups |
| IO18 / IO19 | USB D- / D+ |
| IO20 / IO21 | Debug UART RX / TX (J3) |

## Bill of materials

About 40 parts. All resistors and capacitors are 0603.

| Ref | Part | Value / part number | Footprint |
|---|---|---|---|
| U1 | USB ESD protection | USBLC6-2SC6 | SOT-23-6 |
| U2 | LiPo charger | MCP73831-2 | SOT-23-5 |
| U3 | 3.3 V LDO | AP2112K-3.3 | SOT-23-5 |
| U4 | MCU + BLE | ESP32-C3-MINI-1 | Espressif module |
| U5 | 433 MHz radio | EBYTE E07-M1101S (CC1101) | custom (`rayan_parts`) |
| Q1 | Battery-to-system switch | DMG2305UX P-MOSFET | SOT-23 |
| D2 | USB-to-system diode | B5819W Schottky | SOD-123 |
| D1, D3 | Charge LED, status LED | 0603 LED | 0603 |
| J1 | USB-C receptacle | HRO TYPE-C-31-M-12 | USB-C 16P |
| J2 | Battery connector | JST PH 2-pin | S2B-PH-K horizontal |
| J3 | Debug UART header | 1x4, 2.54 mm | pin header |
| J4 | Antenna connector | Amphenol 132289 SMA | edge mount |
| SW1, SW2 | RESET, BOOT | tactile switch | TL3342 |
| R13, C12, C13 | Antenna pi-match | 0R, DNP, DNP | 0603 |
| R1, R2 | USB-C CC pull-downs | 5.1k | 0603 |
| C1-C10, other R | Decoupling, pull-ups, dividers, LED resistors | see schematic | 0603 |

*DNP = do not populate.* C12 and C13 leave room to tune the antenna match on the bench.

## Repo layout

```
hardware/   KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb) + rayan_parts library
docs/       schematic PDF, renders, 3D model
fab/        Gerber + drill zip
firmware/   (planned) ESP32 BLE-to-CC1101 bridge
```

## Next version

- Buck-boost regulator so the full battery range is usable
- 4-layer stackup for a cleaner RF ground
- PCB trace antenna option instead of the SMA

## Legal note

Low-power 433 MHz devices are licence-exempt in Canada under ISED rules. This board is for transmitting to and receiving from my own devices only.

## License

Hardware design files are released under the [CERN Open Hardware Licence v2, Permissive](LICENSE) (CERN-OHL-P-2.0).
