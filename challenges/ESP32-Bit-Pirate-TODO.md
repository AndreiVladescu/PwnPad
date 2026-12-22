# Solving the PwnPad challenges with the ESP32 Bit Pirate (+ Dock)

Status: **planning, nothing here is tested on hardware yet.** Tick items off as they are
verified, and note the firmware version used.

Legend:
- ✅ should be doable with the Bit Pirate alone
- ⚠️ doable with caveats or extra parts
- 🛠️ needs a new Bit Pirate firmware feature
- ❌ needs other equipment

Firmware features referenced below are from
[geo-tp/ESP32-Bus-Pirate](https://github.com/geo-tp/ESP32-Bus-Pirate) (checked at `9447086`).

## Common setup

- [ ] Set the dock's I/O voltage switch to **5 V** (the PwnPad is a 5 V board).
- [ ] Power the **dock first**, then the PwnPad. Disconnect the wires before switching
      the dock off: its TMUX1574 switches only tolerate 3.6 V while unpowered.
- [ ] Power the PwnPad from its own barrel jack. Connect GND, but leave dock `VIO` off
      the PwnPad's 5 V rail.
- [ ] Any dock IO can take any role: set the pins with `config` in each mode.

Where the signals are on the PwnPad:

| Signal | Header pin(s) |
|---|---|
| UART `RX` / `TX` (ATmega PD0 / PD1) | `U5` pin 2 / pin 3 (also `JP3` pins 5 / 6) |
| I²C `SDA` / `SCL` (PC4 / PC5) | `U6` pin 2 / pin 3 (also `JP4` pins 8 / 7) |
| SPI `MISO` / `MOSI` / `SCK` | `H1` pins 2 / 3 / 4 (`H1` pin 1 is D10, **not** RESET) |
| ATmega `RESET` | `JP3` pin 3 (module socket), or the `SW3` / `R8` node |
| Buttons `SIGNAL_DOT/DASH/SPACE/OK` | `JP3` pin 12, `JP4` pins 1–3 (active high, 1 k pull-downs) |
| `LED1/2/3_HIGH` (PD2–PD4) | `JP4` pins 4–6 |
| 5 V supply glitch point | `JP2` (5VREG / GND), with `JP1` removed |
| GND | `U5` pin 4, `U6` pin 4, `H1` pin 6, `JP3` pin 2 |

## Tooling to set up once

- [ ] **UART:** UART mode (`config`, `sniff`, `bridge`, `autobaud`, `scan`), plus the
      USB-UART bridge adapter for host scripts.
- [ ] **ISP:** the AvrDude Bus Pirate adapter (`adapter` in USB mode). Test with
      `avrdude -c buspirate -p m328p -P /dev/ttyACM0`.
- [ ] **Logic analyzer:** the SUMP adapter with PulseView/sigrok, 8 channels. Measure the
      real usable sample rate: it is software sampled, whatever the 200 MHz it advertises.
- [ ] **OpenOCD:** `jtag` → `openocd` reboots into the OpenOCD Bus Pirate JTAG/SWD adapter
      (`interface buspirate`, `transport select swd` / `jtag`).

## Per challenge

### 1. Serial Snitch ✅
- [ ] Select challenge 1 on `PH1`.
- [ ] `uart scan` on the candidate pins to locate TX.
- [ ] `autobaud` on TX (the rate is standard here).
- [ ] `bridge` and use the command interface to unlock the lighting grid.

### 2. Echo Chamber ✅ (do not trust `autobaud` here)
- [ ] `autobaud` **snaps to the nearest standard rate**, so it will mislead on a
      non-standard baud.
- [ ] Capture TX with the logic analyzer, measure the shortest bit time, and compute
      baud = 1 / bit time.
- [ ] Set that custom rate with UART `config`, then `bridge` and read the flag.

### 3. Bus Whisperer ✅
- [ ] I²C `config` with SDA/SCL on any two dock IOs.
- [ ] `sniff` (or `monitor`) to see the traffic, then `scan` / `identify` to list the
      devices.
- [ ] Decode the hidden message from the captured transactions.

### 4. Invisible Wires ✅
- [ ] `sniff` to learn which address the PwnPad polls and what it sends.
- [ ] `slave <addr>` to answer as the missing board. Check whether `slave` can return
      *chosen* response bytes or only logs the master; if only logs, that's 🛠️ (add
      a programmable slave response).

### 5. Code Heist ✅
- [ ] Wire MOSI/MISO/SCK, with CS → ATmega `RESET`.
- [ ] `avrdude -c buspirate -p m328p -U flash:r:dump.hex:i`
- [ ] Find the hardcoded password in the dump, then enter it on the keypad.
- [ ] Check first whether this challenge sets the lock bits; if it does, the flash dump
      won't work this way.

### 6. Hard Leak ✅
- [ ] Same wiring as 5.
- [ ] `avrdude -c buspirate -p m328p -U eeprom:r:eeprom.bin:r`, then read the flag.

### 7. Power Trip 🛠️ + ⚠️ (extra MOSFET needed)
- [ ] Hardware: a logic-level MOSFET across `JP2` (5VREG → GND), with `JP1` removed. The
      Bit Pirate has no crowbar FET of its own.
- [ ] Drive the MOSFET gate from a **native ESP32 GPIO** (3.3 V push-pull), not through
      the dock's TXS0108E: its weak pull-ups give a slow, soft gate edge.
- [ ] 🛠️ Firmware: the UART `glitch` command currently prints "Not Yet Implemented",
      and `dio pulse` is manual, software timed and in µs. Needed: an edge-triggered,
      delayed pulse, e.g. `glitch <trig_gpio> <out_gpio> <delay_ns> <width_ns>`, built on
      RMT/MCPWM or dedicated GPIO so the jitter stays low.
- [ ] Trigger = the PwnPad's `SDA` (per the challenge). Sweep the delay and width, and
      watch UART at 9600 baud for the flag (a second dock IO in UART mode).
- [ ] Until the firmware exists, use a Pico for the trigger and pulse, and the Bit Pirate
      for UART.

### 8. Glitch Storm 🛠️ + ⚠️
- [ ] Find the new trigger pin: capture all candidate pins with the logic analyzer and
      look for the one that toggles just before the protected check.
- [ ] Then proceed as in 7.

### 9. Clock Spy ✅ / ⚠️
- [ ] Logic analyzer: one channel on the OK button line (`SIGNAL_OK`), one on UART TX
      or the relevant `LEDx_HIGH`. Measure OK-press → response time for each candidate
      digit.
- [ ] Enter digits by hand, or automate by driving the button lines from the dock. To
      verify: whether the TXS0108E can hold a line high against the 1 k pull-down. If
      not, add a small transistor/buffer per button.
- [ ] The PIN changes on reboot, so don't reset between attempts. Read the flag on
      UART at 9600 baud.

### 10. Tempo Leak ✅ / ⚠️
- [ ] Same as 9, but timing is measured after the 4th digit. Build the PIN digit by
      digit, holding the known prefix fixed.

### 11. Chaos Chain: Glitchgate 🛠️ + ⚠️
- [ ] Baud: logic analyzer bit-time measurement, as in 2.
- [ ] Glitch past the UART login, as in 7. Trigger on the login prompt's UART traffic
      (the `uart trigger` pattern matcher could give the timing reference).

### 12. Chaos Chain: Timebomb ✅ / ⚠️
- [ ] Find the relocated UART: `uart scan` across up to 8 candidate pins, or the logic
      analyzer on all of them.
- [ ] Baud: bit-time measurement, as in 2.
- [ ] Timing attack: as in 9 / 10.

### 13. Pizza Order ❌ (stretch goal)
- [ ] Needs an oscilloscope on `JP5` (the R14 shunt). The ESP32's ADC (`analogic`) is far
      too slow for simple power analysis.
- [ ] Stretch: check whether the deliberately exaggerated leaks show up with an
      external amplifier on the shunt + `analogic`.

### 14. Ladybirds ✅ / ⚠️ (STM32 module)
- [ ] Check the module's target voltage first. If it is 3.3 V, set the dock I/O switch
      to 3.3 V for this challenge.
- [ ] `jtag` → `openocd`, then `openocd -f interface/buspirate.cfg -c "buspirate port /dev/ttyACM0; transport select swd" -f target/stm32f1x.cfg`.
- [ ] `gdb-multiarch` → `target extended-remote :3333`, halt, find the check, patch the
      memory location.
- [ ] Expect it to be slow (Bus Pirate protocol); fine for halting and patching.

### 15. Ladybird: I Am Your Father ✅ / ⚠️ (STM32 module)
- [ ] Same adapter with `transport select jtag`.
- [ ] `dump_image` the flash, analyse offline, patch, and write it back.
- [ ] Dumping all of flash over the Bus Pirate protocol will be slow but should work.

## Firmware work this list depends on (🛠️)

- [ ] Edge-triggered, delayed glitch pulse output with ns-level resolution
      (challenges 7, 8, 11).
- [ ] Confirm or extend I²C `slave` to send programmable responses (challenge 4).
- [ ] Optional: a "custom baud from measured bit time" helper in UART mode
      (challenges 2, 11, 12).

## Summary

| Status | Challenges |
|---|---|
| ✅ Bit Pirate alone | 1, 2, 3, 4*, 5, 6, 9, 10, 12, 14, 15 |
| 🛠️ firmware feature + MOSFET | 7, 8, 11 |
| ❌ needs an oscilloscope | 13 |

\* 4 depends on the I²C `slave` command supporting chosen replies.
