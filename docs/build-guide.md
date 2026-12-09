# 433 MHz radio board: build guide

Designing a battery-powered 433 MHz transceiver: an ESP32-C3 talks to a phone over Bluetooth and drives a CC1101 radio through an SMA antenna. Every connection is listed, so you can follow along in KiCad 10 and understand why each one is there.

## What you need to install

| What | Why | How |
| --- | --- | --- |
| **KiCad 10** | Schematic, layout, 3D, Gerbers | [kicad.org/download](https://www.kicad.org/download/) |
| **Espressif KiCad library** | Official symbol and footprint for the ESP32-C3-MINI-1 | Download `espressif-kicad-addon.zip` from [Espressif's GitHub releases](https://github.com/espressif/kicad-libraries) (don't unzip it). In KiCad: **Plugin and Content Manager > Install from File**. Parts show up under `PCM_Espressif`. |
| **Git + a GitHub account** | For the portfolio repo | [git-scm.com](https://git-scm.com/) |

One part is **not** in any library: the CC1101 radio module (E07-M1101S). Its symbol and footprint are drawn from the datasheet in Part 5.

Datasheets:

- [ESP32-C3-MINI-1](https://documentation.espressif.com/esp32-c3-mini-1_datasheet_en.html)
- [E07-M1101S (CC1101 module) user manual](https://www.rcscomponents.kiev.ua/datasheets/e07-m1101s_usermanual_en_v1_20.pdf)
- [MCP73831 battery charger](https://cdn.sparkfun.com/assets/2/c/c/5/a/MCP73831.pdf)
- [AP2112K 3.3 V regulator](https://cdn.sparkfun.com/assets/2/e/d/f/2/AP2112_datasheet.pdf)

## Block diagram

Read it top to bottom for power: USB-C or the battery feeds the power path, the regulator makes 3.3 V, and that powers the ESP32 and the radio. Read the bottom row left to right for data: phone, Bluetooth, ESP32, SPI, radio, antenna. Each box is one region of the schematic.

## Parts list (BOM)

About 40 parts. All resistors and capacitors are **0603** (`Resistor_SMD:R_0603_1608Metric`, `Capacitor_SMD:C_0603_1608Metric`).

| Ref | Part | Value / part number | KiCad symbol | KiCad footprint |
| --- | --- | --- | --- | --- |
| J1 | USB-C receptacle | HRO TYPE-C-31-M-12 | `USB_C_Receptacle_USB2.0_16P` | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` |
| R1, R2 | CC pull-downs | 5.1k | `R` | 0603 |
| U1 | USB ESD protection | USBLC6-2SC6 | `USBLC6-2SC6` | `Package_TO_SOT_SMD:SOT-23-6` |
| D1 | Schottky, USB to system | B5819W | `D_Schottky` | `Diode_SMD:D_SOD-123` |
| Q1 | P-MOSFET, battery to system | DMG2305UX | `Q_PMOS` | `Package_TO_SOT_SMD:SOT-23` |
| R3 | Q1 gate pull-down | 100k | `R` | 0603 |
| U2 | LiPo charger | MCP73831-2 | `MCP73831-2-OT` | `Package_TO_SOT_SMD:SOT-23-5` |
| R4 | Charge current set | 2k (= 500 mA) | `R` | 0603 |
| C1, C2 | Charger in/out caps | 4.7uF | `C` | 0603 |
| D2, R5 | Charging LED + resistor | red LED, 1k | `LED`, `R` | `LED_SMD:LED_0603_1608Metric`, 0603 |
| J2 | Battery connector | JST PH 2-pin | `Conn_01x02` | `Connector_JST:JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal` |
| U3 | 3.3 V LDO | AP2112K-3.3 | `AP2112K-3.3` | `Package_TO_SOT_SMD:SOT-23-5` |
| C3, C4 | LDO in/out caps | 1uF | `C` | 0603 |
| U4 | MCU + Bluetooth | ESP32-C3-MINI-1 | `PCM_Espressif` | from `PCM_Espressif` |
| C5, C6 | ESP32 decoupling | 10uF, 100nF | `C` | 0603 |
| R6, C7 | EN reset delay | 10k, 1uF | `R`, `C` | 0603 |
| SW1, SW2 | RESET and BOOT buttons | SMD tactile | `SW_Push` | any in `Button_Switch_SMD` |
| R7, R8, R9 | Pull-ups on IO9, IO2, IO8 | 10k | `R` | 0603 |
| D3, R10 | Status LED | green LED, 1k | `LED`, `R` | 0603 |
| R11, R12, C8 | Battery voltage divider | 100k, 100k, 100nF | `R`, `C` | 0603 |
| U5 | 433 MHz radio module | EBYTE E07-M1101S (CC1101) | **custom** | **custom** |
| C9, C10 | Radio decoupling | 10uF, 100nF | `C` | 0603 |
| R13, C11, C12 | Antenna matching network | 0R, DNP, DNP | `R`, `C` | 0603 |
| J3 | SMA edge connector | Amphenol 132289 | `Conn_Coaxial` | `Connector_Coaxial:SMA_Amphenol_132289_EdgeMount` |
| J4 | Debug UART header | 1x4 pin header | `Conn_01x04` | `Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical` |

*DNP = do not populate.* C11 and C12 leave room to tune the antenna match later.

## Schematic, block by block

One A4 sheet split into six regions, each in a titled rectangle. Blocks connect with **net labels** (L). Every name in CAPS is a net label.

Global nets: **VBUS** (5 V from USB), **VBAT** (battery, 3.0 to 4.2 V), **VSYS** (whichever of those powers the board), **+3V3** (regulated), **GND**.

### Part 1: USB-C input and protection

| From | To | Why |
| --- | --- | --- |
| J1 VBUS pins (A4, A9, B4, B9) | VBUS | 5 V from the charger |
| J1 GND pins + SHIELD | GND | |
| J1 CC1 | R1 (5.1k) to GND | Tells the charger to give 5 V |
| J1 CC2 | R2 (5.1k) to GND | Its own resistor, never shared with CC1 |
| J1 D+ (A6 and B6) | USB_DP | USB-C is reversible, so both D+ pins join |
| J1 D- (A7 and B7) | USB_DN | Same for D- |
| J1 SBU1, SBU2 | No-connect flag | Not used for USB 2.0 |
| U1 I/O1 pins | USB_DP | ESD diodes clamp static zaps from the cable |
| U1 I/O2 pins | USB_DN | |
| U1 VBUS / GND | VBUS / GND | |

### Part 2: Battery charger and power path

| From | To | Why |
| --- | --- | --- |
| U2 VDD (pin 4) | VBUS, C1 (4.7uF) to GND | Charger runs from USB |
| U2 VSS (pin 2) | GND | |
| U2 VBAT (pin 3) | VBAT, C2 (4.7uF) to GND | Charges to 4.20 V max |
| U2 PROG (pin 5) | R4 (2k) to GND | Charge current = 1000 / 2 kΩ = 500 mA |
| VBUS > R5 (1k) > D2 anode; D2 cathode | U2 STAT (pin 1) | STAT pulls low while charging, LED lights |
| J2 pin 1 / pin 2 | VBAT / GND | **Check battery polarity**; JST wiring isn't standard |
| D1 anode > cathode | VBUS > VSYS | USB powers the board when plugged in |
| Q1 drain / source / gate | VBAT / VSYS / VBUS | Battery powers the board when USB is unplugged |
| R3 (100k) | Q1 gate to GND | Keeps Q1 on when USB is unplugged |

With USB in, Q1's gate sits at 5 V so Q1 is off, and VSYS comes from USB through D1 while the charger fills the battery. Unplug USB, R3 pulls the gate low, Q1 turns on, and the battery takes over. This is **load sharing**.

### Part 3: 3.3 V regulator and battery sense

| From | To | Why |
| --- | --- | --- |
| U3 VIN and EN | VSYS, C3 (1uF) to GND | EN tied high = always on |
| U3 VOUT | +3V3, C4 (1uF) to GND | |
| U3 GND | GND | |
| VBAT > R11 (100k) > VBAT_SENSE > R12 (100k) > GND | | Halves battery voltage (4.2 V → 2.1 V) for the ADC |
| C8 (100nF) | VBAT_SENSE to GND | Steadies the ADC reading |

Add **PWR_FLAG** on VBUS, VBAT, VSYS and GND so ERC doesn't complain.

Known limitation: below about 3.55 V battery, the LDO can't hold 3.3 V (dropout ~250 mV at full load). A buck-boost would fix this in v2.

### Part 4: ESP32-C3-MINI-1

| ESP32 pin | Connects to | Why |
| --- | --- | --- |
| 3V3 | +3V3, C5 (10uF) + C6 (100nF) at the pin | Decoupling: radios pull current in bursts |
| All GND | GND | |
| EN | R6 (10k) to +3V3, C7 (1uF) to GND, SW1 to GND | Clean power-on reset; SW1 = RESET |
| IO9 | R7 (10k) to +3V3, SW2 to GND | Strapping pin. Hold BOOT while resetting for download mode |
| IO2 | R8 (10k) to +3V3 | Strapping pin, must be high at boot |
| IO8 | R9 (10k) to +3V3 | Strapping pin, must be high for download mode |
| IO18 | USB_DN | Built-in USB serial/JTAG, no USB chip needed |
| IO19 | USB_DP | |
| IO0 | VBAT_SENSE | ADC input |
| IO1 | R10 (1k) > D3 > GND | Status LED |
| IO3 | RF_GDO0 | Radio interrupt / raw data |
| IO4 | SPI_SCK | SPI bus to the radio |
| IO5 | SPI_MISO | |
| IO6 | SPI_MOSI | |
| IO7 | RF_CSN | Radio chip select |
| IO10 | RF_GDO2 | Second radio signal |
| TXD0 (IO21) | J4 pin 2 | Debug UART |
| RXD0 (IO20) | J4 pin 3 | |
| Unused | No-connect flag | Tells ERC it's deliberate |

J4 pinout: 1 = +3V3, 2 = TX, 3 = RX, 4 = GND.

IO3 to IO7 and IO10 go to the radio because they aren't strapping pins.

### Part 5: CC1101 radio and antenna

Make the part first:

1. **Symbol:** Symbol Editor > New Library `rayan_parts` (project-specific) > New Symbol `E07-M1101S`. 10 pins: 1 VCC (power in), 2 GDO0 (out), 3 CSN (in), 4 SCK (in), 5 MOSI (in), 6 MISO/GDO1 (out), 7 GDO2 (out), 8 GND (power in), 9 ANT (passive), 10 GND (power in).
2. **Footprint:** Footprint Editor > library `rayan_parts` > New Footprint. 10 castellated pads from the datasheet's mechanical drawing (module is 13 x 19 mm), outline on `F.Fab` and `F.Silkscreen`, plus courtyard.
3. Set the symbol's Footprint field to `rayan_parts:E07-M1101S`.

| U5 pin | Connects to | Why |
| --- | --- | --- |
| 1 VCC | +3V3, C9 (10uF) + C10 (100nF) at the pin | Max 3.6 V. Never VBAT or VSYS |
| 8, 10 GND | GND | |
| 2 GDO0 | RF_GDO0 | |
| 3 CSN | RF_CSN | |
| 4 SCK | SPI_SCK | |
| 5 MOSI | SPI_MOSI | |
| 6 MISO | SPI_MISO | |
| 7 GDO2 | RF_GDO2 | |
| 9 ANT | RF_ANT | 50 ohm output |
| RF_ANT > R13 (0R) > RF_SMA | J3 centre pin | 0R placeholder in the matching network |
| C11 (DNP) | RF_ANT to GND | Pi-network shunt, empty unless tuning is needed |
| C12 (DNP) | RF_SMA to GND | |
| J3 shield / ground pins | GND | |

### Part 6: Finish and check

1. Tools > **Annotate Schematic**.
2. Inspect > **Electrical Rules Checker**. Fix every error. Pin-type warnings on the custom symbol usually mean a wrong pin type.
3. Tools > **Assign Footprints**: every part matches the BOM.
4. Check each chip's pins against its datasheet. Every pin connected or flagged.

## Layout and routing

2 layers, 1.6 mm, ~60 x 35 mm. `F.Cu` holds parts and most tracks; `B.Cu` is an almost solid ground plane. That ground plane is what makes the radio work.

### Setup

1. Tools > **Update PCB from Schematic** (F8).
2. File > **Board Setup**:
   - Constraints: min clearance 0.2 mm, min track 0.2 mm, min via 0.6 mm / 0.3 mm hole.
   - Net Classes: **Power** (0.5 mm) for VBUS, VBAT, VSYS, +3V3, GND. **RF** for RF_ANT and RF_SMA (width from the calculator in step B).
3. 60 x 35 mm outline on `Edge.Cuts`, 1 mm corner radius.

### Placement

| Where | What | Why |
| --- | --- | --- |
| Left short edge | J1 USB-C, flush with edge | Cable has to reach it |
| Next to J1 | U1 ESD, then U2, D1, Q1, U3 | Power flows left to right; ESD closest to the connector |
| Bottom long edge | J2 battery connector | Easy to plug in |
| Top edge, one end | U4 ESP32, **antenna end overhanging or flush with the edge** | 2.4 GHz PCB antenna needs no copper under or around it |
| Right short edge | J3 SMA, edge-mounted | Antenna sticks out the side |
| Next to J3 | U5 radio, ANT pin facing J3 | RF trace should be millimetres, not centimetres |
| Front edge | SW1, SW2, D2, D3, J4 | Reachable buttons, visible LEDs |
| At each chip's power pin | All decoupling caps | Short cap-pin-ground loop matters most |

Keep the 433 MHz radio and the 2.4 GHz ESP32 antenna at opposite ends.

### Routing order

**A. Antenna keepout.** Place > **Add Rule Area** over the ESP32 antenna region, all copper layers, keep out tracks, vias and fills.

**B. RF trace.** U5 ANT > R13 > J3 as a **coplanar waveguide with ground**: one straight track, ground on both sides, ground plane underneath. Get width and gap for 50 ohms from KiCad's Calculator Tools (TransLine > Coplanar waveguide with ground) or the [JLCPCB impedance calculator](https://jlcpcb.com/pcb-impedance-calculator), 1.6 mm FR-4 (Er ~4.5). No bends, no vias; C11/C12 pads right on the trace.

**C. USB pair.** USB_DP/USB_DN with Route > **Differential Pair** (6). J1 > through U1 pads > ESP32. Short, length-matched, no vias if possible.

**D. Power.** VBUS, VSYS, VBAT, +3V3 at 0.5 mm. Short and direct.

**E. Signals.** SPI and GPIO at 0.25 mm. Keep SPI_SCK away from the RF trace.

**F. Ground.**

1. Place > **Add Filled Zone** on `B.Cu`, GND, whole board.
2. Same on `F.Cu`.
3. **Stitching vias** (GND) every 3 to 5 mm along edges and as a fence along both sides of the RF trace.
4. Press **B** to refill. Remove slivers and islands.
5. Avoid `B.Cu` tracks under the radio module.

### Silkscreen

- J2 + and -, J4 3V3 / TX / RX / GND, buttons RST and BOOT.
- Board name, "v1.0", name and date.
- No silkscreen on pads.

## Checks and portfolio export

- [ ] Inspect > **Design Rules Checker**: zero errors, zones refilled first. Read every warning.
- [ ] View > **3D Viewer** (Alt+3): connectors hang off the right edges, nothing overlaps.

Portfolio package:

1. **Schematic PDF:** Schematic Editor > File > Plot > PDF → `docs/schematic.pdf`.
2. **Renders:** 3D Viewer > File > Export Current View as PNG. Top, bottom, angled → `docs/images/`. Turn on raytracing (Preferences > 3D Viewer).
3. **Fab files:** File > Fabrication Outputs > Gerbers + Drill Files, zipped → `fab/`.
