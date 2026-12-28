# mote-rv1106g3 (RV1106G3 Core Board)

Compact **30.0 x 30.0 mm**, **6-layer**, **1.2 mm** KiCad core board based on the Rockchip **RV1106G3** SoC, designed to stack onto carrier/baseboards via an 80-pin 0.50 mm board-to-board (B2B) expansion connector.

## Hardware Overview

- **SoC**: Rockchip `RV1106G3` (`U1`) with 24 MHz crystal (`Y1`)
- **Wireless**: `AIC8800DC` Wi-Fi / Bluetooth module (`U6`) with 26 MHz crystal (`Y2`) and MHF4 coaxial antenna connector (`J2`)
- **Power Tree**: 5 V input via `J8`, regulated on-board by `EA3036C` (`U2`), `TPS62A01ADRL` (`U4`), `TLV73312PDBV` (`U3`), and `TLV73328PDBV` (`U5`); exports `+3V3` and `+1V8` to the carrier board
- **Camera**: 22-pin MIPI CSI connector (`J4`, Raspberry Pi CSI 22-pin pinout)
- **Storage**: On-board MicroSD card socket (`J1`)
- **Audio**: `NS4150B` mono Class-D speaker amplifier (`U8`) with speaker connector (`J3`)
- **Expansion**: 2x40-pin 0.50 mm female B2B connector (`J8`, `SGD-DC-BF-05-080P`) exposing power rails, 100M Ethernet, USB, UART/debug, JTAG, LCD (`VO_LCDC`), CIF/EMMC, audio, and GPIOs (including `GPIO6_VCC`)

## PCB Specifications

| Parameter | Value |
| --- | --- |
| Dimensions | `30.0 x 30.0 mm` |
| Layer Count | 6 Layers |
| Material | FR-4 |
| Board Thickness | `1.2 mm` (fabrication target) |
| Min Track / Clearance | `0.10 mm / 0.10 mm` (~4 / 4 mil) |
| Via Size | `0.30 mm` drill / `0.50 mm` pad (tented) |
| Surface Finish | ENIG recommended (for 0.50 mm B2B & QFN) |
| Solder Mask / Silkscreen | Black / White (or per fab order) |

## 6-Layer Layer Allocation

| Layer | Type / Role |
| --- | --- |
| `L1 (F.Cu)` | Signal |
| `L2 (In1.Cu)` | GND Plane (`In1.Cu-GND`) |
| `L3 (In2.Cu)` | Signal |
| `L4 (In3.Cu)` | Power / Mixed (`In3.Cu-PWR`) |
| `L5 (In4.Cu)` | GND Plane (`In4.Cu-GND`) |
| `L6 (B.Cu)` | Signal |

> Note: Production boards are fabricated at **`1.2 mm`** total thickness. Please follow the PCB manufacturer's standard 6-layer `1.2 mm` stackup (note: the default stackup entry in `mote-rv1106g3.kicad_pcb` still reflects an earlier `1.561 mm` template).

## Impedance Control & Net Classes

From `mote-rv1106g3.kicad_pro`:

| Net Class | Target Impedance | Trace Width | Edge-to-Edge Gap | Typical Signals |
| --- | --- | --- | --- | --- |
| `100R` | 100 ohm differential | `0.11 mm` | `0.18 mm` | MIPI CSI, 100M Ethernet |
| `90R` | 90 ohm differential | `0.10 mm` | `0.125 mm` | USB |
| `50R` | 50 ohm single-ended | `0.15 mm` | — | RF / Clock |

> When ordering fabrication, request impedance control (`100 ohm` diff, `90 ohm` diff, `50 ohm` single-ended) and allow the PCB manufacturer to adjust final trace widths/gaps for their actual 6-layer `1.2 mm` stackup.

## Schematic Hierarchy

- `mote-rv1106g3.kicad_sch` — Top-level sheet & MicroSD (`J1`)
- `mpu.kicad_sch` — `RV1106G3` SoC & 24 MHz clock
- `pmic.kicad_sch` — Power management (`EA3036C`, `TPS62A01ADRL`, `TLV733xx`)
- `AIC8800x.kicad_sch` — `AIC8800DC` Wi-Fi/BT & MHF4 antenna
- `csi_cam.kicad_sch` — 22-pin MIPI CSI camera interface
- `audio.kicad_sch` — `NS4150B` audio amplifier & speaker interface
- `expand.kicad_sch` — 80-pin 0.50 mm B2B expansion connector (`J8`)

## Companion Baseboard

- Development baseboard: [lanpinguo/rv1106g3_dev](https://github.com/lanpinguo/rv1106g3_dev)