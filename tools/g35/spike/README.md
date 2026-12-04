# G35 hardware spike

A small standalone PlatformIO project, not WLED. It drives one GE Color Effects G-35 string with the slot encoding from `wled00/src/WLEDpixelBus/G35Protocol.h`. Sprint 02 uses it to check the waveform on real bulbs and to measure the margins that later sprints rely on: drive level, intensity ceiling, timing tolerance, frame time and power-up delay.

It uses the ESP-IDF RMT TX driver (`driver/rmt_tx.h`). That is allowed only here: WLED's firmware drives the RMT through `RmtHiDriver` (CLAUDE.md, hard rule 2). The spike has no WiFi.

How it sends: each bulb frame is packed into 82 slot bits with `G35::appendFrameSlots()`. An IDF bytes encoder turns every bit into one RMT symbol built from `G35::slotBit0Word()` / `slotBit1Word()`: 10 µs LOW or 10 µs HIGH at 40 MHz, MSB first. The line idles LOW (`eot_level = 0`).

## Boards and pins

| Env | Board | G35 DATA | Serial |
|---|---|---|---|
| `devkitc` | ESP32-DevKitC (WROOM-32U) | GPIO16 | UART, 115200 |
| `c3` | ESP32-C3 | GPIO4 | native USB CDC (`ARDUINO_USB_CDC_ON_BOOT=1`). For a board with a USB-UART chip, set it to 0 in `platformio.ini` |

Wire the string as described in `docs/g35/hardware.md`: buffer, series resistor, common ground.

## Build, flash, monitor

Run these from this folder (`tools/g35/spike`):

```bash
pio run -e devkitc -t upload
```

```bash
pio device monitor -e devkitc
```

Use `-e c3` for the C3. Add `--upload-port <port>` / `--port <port>` if PlatformIO picks the wrong port. The monitor echoes what you type (`monitor_echo = yes`). End each command with Enter.

## Commands

Numbers are decimal or `0x` hex. `h` prints the help line again.

| Command | What it does |
|---|---|
| `n <count>` | String length, 1–63 (default 50) |
| `e` | Enumerate: frames to addresses 0..n-1 in order, red, intensity 0xCC |
| `t` | Test pattern: red, green, blue fills (1 s each); end-tickle ×8 (first three bulbs red, last three green, the rest off); white for 5 s; yellow, cyan, magenta; off |
| `f <r> <g> <b> [i]` | Fill every bulb with an 8-bit color through `G35::mapColor()`. `i` is the max intensity (capped at 0xCC). Prints the resulting intensity and 4-bit channels |
| `r <addr> <i> <r4> <g4> <b4>` | Send one raw frame. Intensity is not clamped, so 0xFF can be tried |
| `b <i>` | Broadcast intensity (address 63, color fields 0) |
| `s <percent>` | Scale the slot length, 50–200 % of 10 µs (the timing sweep uses 70–140). Applies to every following command |
| `p` | Send a full refresh of n bulbs and print the time from queueing to the end of the last slot, in µs |
| `w <ms>` | Power-up delay test. Prompts "unplug and replug string power, then press Enter"; after Enter it waits `<ms>`, enumerates, then fills white |

Every update of all bulbs (`e`, `t`, `f`, `p`) sends the frames for addresses 0..n-1 in order, so it also enumerates a freshly powered string.

After a `w` test, run `t` and watch the end-tickle: the first three bulbs must be red and the last three green. If not, addresses were assigned out of order, and the string needs a power cycle.
