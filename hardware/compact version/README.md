# PwnPad Compact

A smaller, cheaper respin of the PwnPad v1.0 board, plus a direct interface to the
[ESP32 Bit Pirate Dock](https://github.com/AndreiVladescu/ESP32-Bus-Pirate-Dock).

| | PwnPad v1.0 | PwnPad Compact |
|---|---|---|
| Board size | 150 x 100 mm | **92 x 68 mm** |
| Board area | 15 000 mm² | **6 256 mm² (2.4x smaller)** |
| Layers | 2 | 2 |
| Assembly | all through-hole | all through-hole (same BOM) |
| EDA tool | EasyEDA | KiCad 10 |

Both JLCPCB and PCBWay price anything up to 100 x 100 mm in their cheapest tier, so
staying under that is where the saving comes from — a 150 x 100 mm board falls into the
next size bracket.

## Status

- Schematic: **complete, ERC clean (0 errors, 0 warnings)**, netlist verified
  pin-for-pin against `../original version/schematics/Schematic_PwnPad-v1.0.pdf`.
  It is drawn as one A3 sheet split into functional blocks (power input, MCU supply /
  power analysis, fault injection, microcontroller, dock, CTF controls, challenge
  select, probe headers, module interface). Every block is wired; supplies use power
  symbols (`VIN`, `VCC`, `5VREG`, `POWERIN`, `GND`) and only the MCU signals that run
  between blocks use local net labels. `JP1`/`JP6` (normally fitted) and `JP7`/`JP9`
  (normally open) are drawn as jumpers rather than generic 2-pin connectors.
- PCB: **fully routed, DRC clean** (0 violations, 0 unconnected, schematic parity
  clean). 2 layers, 17 vias, GND poured on both layers.
- Design rules: 0.3 mm default track (0.6 mm on a `Power` net class covering
  `VIN`/`VCC`/`5VREG`/`POWERIN`), 0.2 mm clearance, 0.7/0.35 mm vias. `GND` is a
  plane — both copper layers are GND pours (0.3 mm clearance, thermal reliefs), so it
  is no longer in the `Power` track class. All well inside JLCPCB/PCBWay capability.

## The circuit is unchanged

Every net from PwnPad v1.0 is reproduced exactly: the 7805 supply with its `JP1` decap
jumper, the ATmega328P-PU with its 16 MHz crystal, `JP6`/`JP7`/`JP5` + the 100 R shunt
for power-analysis mode, `JP2` glitch interface, the 5-bit challenge selector (`PH1`
with 220 R pulldowns), the four CTF buttons, three LEDs, the I²C/UART/SPI probe headers,
and the `JP3`/`JP4` module interface.

`JP3` and `JP4` are kept **15.24 mm apart on a 2.54 mm grid**, so the existing BLE,
I²C EEPROM, STM32F1x and Protoboard modules in `../../modules/` still plug straight in.

### What is new

| Ref | What | Why |
|---|---|---|
| `J1` | 1x10 header, wired 1:1 to the dock's `CN1`/`J3` | plug the Bit Pirate Dock straight in |
| `JP9` | 2-pin, `DOCK_VIO` ↔ `5VREG`, **open by default** | optionally power the PwnPad from the dock |
| `Q1` | IRLZ44N crowbar MOSFET across the 5 V rail, **DNP** | on-board voltage fault injection |
| `R15` | 10 k gate pull-down for `Q1` | keeps the FET off when nothing drives it |
| `JP8` | 2-pin glitch trigger in (gate, GND) | feed `Q1` from a dock IO, a Pico, anything |

With `Q1` left unpopulated the board is electrically identical to v1.0, and `JP2` still
exposes the bare rail for an external MOSFET exactly as before.

## Connecting to the ESP32 Bit Pirate Dock

The dock brings out eight level-translated IO lines plus `VIO` and `GND` on `CN1`
(and the duplicate header `J3`). `J1` on the PwnPad uses that **exact pin order**, so a
straight-through 10-way dupont or IDC cable is all you need.

| Dock pin | Dock net | ESP32-S3 | PwnPad net | ATmega pin |
|---|---|---|---|---|
| 1 | `VIO` | — | `DOCK_VIO` → `JP9` | (open by default) |
| 2 | `IO13` | GPIO13 | `TX` | 3 — PD1 |
| 3 | `IO12` | GPIO12 | `RX` | 2 — PD0 |
| 4 | `IO11` | GPIO11 | `A4_SDA` | 27 — PC4 |
| 5 | `IO10` | GPIO10 | `A5_SCL` | 28 — PC5 |
| 6 | `IO18` | GPIO18 | `D11_MOSI` | 17 — PB3 |
| 7 | `IO17` | GPIO17 | `D12_MISO` | 18 — PB4 |
| 8 | `IO16` | GPIO16 | `D13_SCLK` | 19 — PB5 |
| 9 | `IO15` | GPIO15 | `RESET` | 1 — PC6 |
| 10 | `GND` | GND | `GND` | 8, 22 |

> **Set the dock's I/O voltage switch to 5 V before connecting anything.** The PwnPad is
> a 5 V board. At 1.8 V or 3.3 V the dock will not see the PwnPad's logic highs, and the
> PwnPad's 5 V outputs would be driving the translator's low side.

Pins 6–9 are deliberately in AVR ICSP order (MOSI / MISO / SCK / RESET), so the dock can
act as an ISP programmer for the PwnPad's own ATmega: put it in SPI mode, assign CS to
`IO15`, hold it low and issue the ISP command sequence by hand.

The Bit Pirate firmware assigns pins per mode at runtime (`config` in each mode), so the
above is a wiring map, not a fixed firmware configuration.

### `JP9` — powering the PwnPad from the dock

Fit a jumper on `JP9` and the dock's `VIO` rail feeds `5VREG` directly, so the whole
setup runs off the ESP32's USB cable with no wall wart.

**Leave `JP9` open whenever the barrel jack is in use.** With both connected you are
tying the 7805's output to the dock's regulator output, and the glitch crowbar would be
shorting the dock's rail rather than a current-limited 7805.

### Which challenges the dock can actually do

| # | Challenge | With the dock |
|---|---|---|
| 1, 2 | Serial Snitch, Echo Chamber | **Yes** — UART mode, baud auto-detect, sniff and bridge |
| 3 | Bus Whisperer | **Yes** — I²C sniff |
| 4 | Invisible Wires | **Yes** — the firmware's I²C slave mode stands in for the missing device |
| 5, 6 | Code Heist, Hard Leak | **Probably** — needs AVR ISP commands driven by hand over raw SPI with `IO15` as RESET. Not a one-command operation |
| 7, 8, 11 | Power Trip, Glitch Storm, Glitchgate | **Only with `Q1` fitted**, and see the caveat below |
| 9, 10, 12 | Clock Spy, Tempo Leak, Timebomb | **Yes** — the dock bridges UART to the PC and your host script does the timing |
| 13 | Pizza Order | **No** — needs an oscilloscope on `JP5` |
| 14, 15 | Ladybirds, I Am Your Father | **Partly** — the firmware has a JTAG/SWD mode, but it is aimed at pinout scanning. Memory patching and firmware dumps probably still want a real SWD probe |

## The glitch trigger (`Q1` / `R15` / `JP8`)

### What voltage glitching needs

Challenges 7, 8 and 11 work by *crowbar glitching*: you short the MCU's supply rail to
ground for a few hundred nanoseconds at exactly the right moment. The ATmega briefly
browns out, an instruction fetch is corrupted, and a check gets skipped. Two things have
to be true for it to work:

1. **The rail has to actually collapse.** That is what `JP1` is for — open it and the
   0.1 µF output capacitor `C3` is disconnected, so there is nothing holding the rail up.
2. **The short has to be fast and low-impedance.** This is where the on-board FET earns
   its place.

### Why on-board beats a FET on flying leads

Today the documented workflow is a Raspberry Pi Pico plus a loose MOSFET wired to `JP2`.
That works, but the loop from the FET through two 10 cm dupont wires back to the board
has enough inductance to blunt the edge — the rail sags instead of snapping down, and
the glitch window smears out. A FET soldered across the rail with centimetre-long traces
gives a much sharper, far more repeatable glitch.

The second thing it buys you is that **the trigger becomes a logic signal**. Instead of
"bring your own power switch", `JP8` is just a gate input with a 10 k pull-down:

```
            5VREG ──┬──────────────► to the ATmega (via JP6)
                    │
                  D │
          ┌─────────┤ Q1  IRLZ44N
          │       S │
   JP8.1 ─┴─ G      │
   (TRIG)  │        │
          R15      │
          10k       │
           │        │
          GND ──────┴──────────────
```

Drive `JP8.1` high for ~200 ns and the rail is crowbarred. Anything that can produce a
fast pulse can now glitch the PwnPad: a Pico, an FPGA, a ChipWhisperer, or one of the
dock's IO lines. `R15` guarantees the FET stays off while nothing is driving it, so a
populated `Q1` is safe to leave fitted.

### Triggering it from the dock

`J1` uses all eight of the dock's translated IOs, so `JP8` gets its own 2-pin header
rather than stealing one. To glitch from the dock, move one wire: during a UART-based
glitch (challenges 7, 8 and 11) the SPI lines are idle, so pull the `IO16`/`D13_SCLK`
wire off `J1` pin 8 and put it on `JP8` pin 1. `JP8` sits next to `J1` on the board so
that is a single jumper move. `JP8` pin 2 is ground, for the trigger source's reference.

The classic sequence is then: talk UART to the PwnPad on `IO13`/`IO12`, watch for the
prompt or send the password, wait N microseconds, pulse the trigger.

**Be honest with yourself about the ESP32 as a glitcher, though.** An ESP32-S3 running
FreeRTOS is not a deterministic pulse generator — sub-microsecond, jitter-free timing is
hard, the Bit Pirate firmware has no "power glitch" command today, and the dock's
TXS0108E translators add a few nanoseconds of their own. Expect to need many more
attempts than with a Pico, and expect to write firmware support for it. For *reliable*
glitching, keep using a Pico on `JP8` — the on-board FET makes that setup better too.
The dock's value here is that one device does the UART conversation *and* the trigger.

## Floorplan notes

- `JP3`/`JP4` sit at the right-hand edge so a plugged-in module (30.6 x 41.9 mm, see
  `../../modules/Module Dimensions Guide.pdf`) overhangs the board instead of covering
  it. It still shadows roughly **x 63–94, y 12–54 mm** from the board's top-left corner,
  so that area is deliberately left free of anything tall or anything you need to press
  — in particular `Q1` (a TO-220 when fitted) and `R15` sit just outside it.
- Power runs left to right along the top edge: barrel jack, switch, 7805, decap jumper,
  then the MCU-supply / power-analysis jumpers right above the ATmega's supply pins.
- The ATmega sits in the middle with the 16 MHz crystal and its two 22 pF caps directly
  under `XTAL1`/`XTAL2`, and the three LEDs + resistors directly under `PD2`–`PD4`.
- The five buttons (four CTF buttons + reset) form one row along the bottom edge, each
  with its pull-down right above it, away from the module.
- Probe headers (I²C, UART, SPI) run down the left edge; the dock header and its two
  option jumpers are along the bottom edge.
- There are **no mounting holes** — they were traded away for size. Easy to add if you
  want a case.

## Things to check before you order

1. **The barrel jack footprint.** KiCad has no `DC-005` / `PC-GK2.1` footprint, and the
   generic `BarrelJack_Horizontal` gives no clue which of its three pads is the sleeve
   and which is the switch contact. `pwnpad-compact.pretty/BarrelJack_DC005_Horizontal`
   reuses that geometry with the pads renumbered to match KiCad's
   `Connector:Barrel_Jack_Switch` symbol — **pad 1 = centre (+), pad 2 = sleeve (GND),
   pad 3 = switch (left unconnected)** — and marks `+` and `GND` on the silkscreen.
   Put a meter on your actual jack and confirm before committing to fab. This is the one
   thing in the design I could not resolve from the repository alone.
2. **The slide switch.** `SW` uses a plain 1x03 2.54 mm header footprint, which fits an
   SS-12D00G2 or any 3-pin SPDT slide switch — but there are no holes for the two
   mounting lugs, so clip them.
3. **`JP9` must be open** if you are powering from the barrel jack.

## Files

```
pwn-pad-compact.kicad_pro    project (design rules + net classes set up)
pwn-pad-compact.kicad_sch    schematic - complete, ERC clean
pwn-pad-compact.kicad_pcb    placed and routed, DRC clean
pwnpad-compact.kicad_sym     project power symbols (VIN, 5VREG, POWERIN)
pwnpad-compact.pretty/       project footprints (the DC-005 barrel jack)
sym-lib-table, fp-lib-table  register the two project libraries
BOM.csv                      grouped bill of materials
```
