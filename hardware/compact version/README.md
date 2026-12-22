# PwnPad Compact

A smaller, cheaper board layout for PwnPad v1.0. **The circuit is unchanged.** Only the
PCB is new.

| | PwnPad v1.0 | PwnPad Compact |
|---|---|---|
| Board size | 150 x 100 mm | **92 x 68 mm** |
| Board area | 15 000 mm² | **6 256 mm² (2.4x smaller)** |
| Layers | 2 | 2 |
| Assembly | all through-hole | all through-hole (same parts) |
| EDA tool | EasyEDA | KiCad 10 |

JLCPCB and PCBWay both put anything up to 100 x 100 mm in their cheapest tier. That is
where the saving comes from: a 150 x 100 mm board falls into the next size bracket.

## Status

- Schematic: **complete, ERC clean (0 errors, 0 warnings)**. Every v1.0 net is
  reproduced, including both barrel-jack contacts (sleeve and switch) on GND. It is one
  A3 sheet split into framed functional blocks. Supplies use power symbols (`VIN`,
  `VCC`, `5VREG`, `POWERIN`, `GND`), and only the MCU signals that run between blocks use
  net labels.
- PCB: **fully routed, DRC clean** (0 violations, 0 unconnected, schematic parity clean).
  2 layers, GND poured on both layers and stitched with vias.
- Design rules: 0.3 mm default track (0.6 mm on a `Power` net class covering
  `VIN`/`VCC`/`5VREG`/`POWERIN`), 0.2 mm clearance, 0.7/0.35 mm vias. `GND` is a plane
  (0.3 mm clearance, thermal reliefs). All well inside JLCPCB/PCBWay capability.

## Same circuit, same modules

Everything from PwnPad v1.0 is here, net for net:
- the 7805 supply with its `JP1` decap jumper;
- the ATmega328P-PU with its 16 MHz crystal;
- `JP6`/`JP7`/`JP5` and the 100 R shunt for power-analysis mode;
- the `JP2` glitch interface;
- the 5-bit challenge selector (`PH1` with 220 R pulldowns);
- the four CTF buttons and three LEDs;
- the I²C/UART/SPI probe headers;
- the `JP3`/`JP4` module interface.

`JP3` and `JP4` are kept **15.24 mm apart on a 2.54 mm grid**, so the existing BLE,
I²C EEPROM, STM32F1x and Protoboard modules in `../../modules/` still plug straight in.

The crystal footprint is the low-profile HC-49S (`Crystal_HC49-4H_Vertical`), matching
v1.0's CY16BPS part. It also has to stay low because it sits under a plugged-in module.

## Floorplan notes

Coordinates are mm from the board's top-left corner (the board is 92.1 x 68.1 mm).

- `JP3`/`JP4` sit at the right-hand edge. A plugged-in module shadows part of the board,
  so nothing tall goes there:
  - the generic 30.6 x 41.9 mm outline (`../../modules/Module Dimensions Guide.pdf`)
    covers about **x 63–94, y 13–55**;
  - the larger **STM32F1x** module (58.2 x 54.7 mm) covers about **x 36–94, y 12–67**,
    sitting 8.5–11 mm above the board.

  Everything under it is low: the DIP-28, the HC-49S crystal, 3 mm LEDs and vertical
  resistors. `SW6` and `SW3` (RESET) are partly under the STM32 module.
- Power runs along the top: barrel jack, `SW7`, 7805, `C4`/`C3`, decap jumper, then the
  MCU-supply / power-analysis jumpers above the ATmega.
- The ATmega is in the middle, with the crystal and its 22 pF caps below
  `XTAL1`/`XTAL2`, and the LEDs and their resistors below `PD2`–`PD4`.
- The four CTF buttons and RESET form one row along the bottom edge, each with its
  pull-down above it.
- The probe headers (I²C, UART, SPI) run down the left edge.
- There are **no mounting holes**; they were traded away for size.

## Things to check before you order

1. **The barrel jack footprint.** KiCad has no `DC-005` / `PC-GK2.1` footprint.
   `pwnpad-compact.pretty/BarrelJack_DC005_Horizontal` reuses the generic
   `BarrelJack_Horizontal` geometry, with the pads numbered to match KiCad's
   `Connector:Barrel_Jack_Switch` symbol:
   - pad 1 = centre (+)
   - pad 2 = sleeve (GND)
   - pad 3 = switch (GND, as on v1.0)

   `+` and `GND` are marked on the silkscreen. Put a meter on your actual jack and
   confirm before committing to fab.
2. **The slide switch.** `SW7` uses a plain 1x03 2.54 mm header footprint. That fits an
   SS-12D00G2 or any 3-pin SPDT slide switch, but there are no holes for the two
   mounting lugs, so clip them.

## Files

```
pwn-pad-compact.kicad_pro    project (design rules + net classes set up)
pwn-pad-compact.kicad_sch    schematic - complete, ERC clean
pwn-pad-compact.kicad_pcb    placed and routed, DRC clean
pwnpad-compact.kicad_sym     project power symbols (VIN, 5VREG, POWERIN)
pwnpad-compact.pretty/       project footprints: DC-005 barrel jack, Bit Pirate logo
sym-lib-table, fp-lib-table  register the two project libraries
BOM.csv                      grouped bill of materials
```
