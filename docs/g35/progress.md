# G35 progress board

Claude reads this file at the start of every session and updates it at the end of every sprint (`/sprint-close`). Keep entries short and factual. Write "verified" only for things that were actually run or observed.

## Status

| # | Sprint | Status | Closed | Commit |
|---|---|---|---|---|
| 00 | Setup and baseline builds | waiting on human gate | | |
| 01 | Protocol core and host tests | done | 2026-12-04 | |
| 02 | Hardware spike (standalone) | not started | | |
| 03 | G35Bus and RMT slot transport | not started | | |
| 04 | First light: TYPE_G35 in WLED | not started | | |
| 05 | Settings UI | not started | | |
| 06 | Color fidelity and performance | not started | | |
| 07 | Power, enumeration, four strings | not started | | |
| 08 | Hardening and release | not started | | |

Status values: `not started` · `in progress` · `blocked: <reason>` · `waiting on human gate` · `done`

## Current focus

Next: **Sprint 02** (standalone hardware spike; needs the DevKitC, a G35 string and, for gate C, a C3). Sprint 00 is complete except the C3 part of Gate A, which Michael deferred until he has a C3 board (see Open questions).

Carry-over for Sprint 02 (Michael, 2026-12-04):
1. Add this PR rule to the sprint workflow in `CLAUDE.md`, then follow it: before pushing a sprint branch, write the PR description with Michael (the `.github/PULL_REQUEST_TEMPLATE.md` sections, his summary in his own words, an AI-involvement declaration, `_You are interacting with an AI system_` as the last line). The Claude Code UI creates a PR as soon as the branch is pushed; replace that PR's description with the agreed one right away. Michael merges only after that. Why: the auto-generated descriptions of #1 and #3 were merged before they were fixed, and #3's claimed reviews and code Michael had not confirmed.

Sprint 01 carry-overs, closed: `CLAUDE.md` branch wording fixed in Sprint 01. PR #3 (Sprint 01) was merged with the auto-generated description; afterwards its description was replaced with a neutral, corrected one that states nothing on Michael's behalf. PR #1 stays as merged.

## Baseline (filled in by Sprint 00)

| Env | Flash used | RAM used | Notes |
|---|---|---|---|
| esp32dev_g35 | 1,334,851 / 1,572,864 B (84.9%) | 86,888 / 327,680 B (26.5%) | Upstream at bee516b, no `wled00/` changes. PlatformIO 6.2.0, tasmota platform 2026.05.50, arduino-esp32 v3.3.8.260506 |
| esp32c3_g35 | 1,320,250 / 1,572,864 B (83.9%) | 74,120 / 327,680 B (22.6%) | Same baseline |

## Hardware findings

These are facts observed on the real strings. Later sprints rely on them.

| Date | Board / pin / drive | Finding |
|---|---|---|
| | | Direct 3.3 V drive works? |
| | | Intensity above 0xCC: any visible effect or problems? |
| | | Timing margin (spike sweep): min/max slot length that still works |
| | | Measured full-frame time for 50 bulbs |
| | | Minimum power-up delay before enumeration |

## Decisions log

| Date | Decision | Why | ADR |
|---|---|---|---|
| 2026-12-02 | Slot encoding through the existing RmtHiDriver | No ISR changes; shares RMT allocation | ADR-1 |
| 2026-12-02 | TYPE_G35 = 39, a digital type under BusDigital | Reuses brightness, ABL, segments and config | ADR-2, ADR-3 |
| 2026-12-02 | Target: up to 4 strings on one ESP32-DevKitC (one RMT channel each, sent in parallel); C3 = 1 string | Michael's planned installs use up to 4 strings per controller | architecture §6 |
| 2026-12-04 | `mapColor()` caps `maxIntensity` at `MAX_INTENSITY` (0xCC); `maxIntensity = 0` maps every color to off. `packFrame()` stays raw | Hard rule 5 enforced where colors are made; the spike can still send raw intensities | brief 01 |
| 2026-12-04 | `slotBit0Word`/`slotBit1Word` split odd tick counts as t/2 + (t - t/2); added `G35::FRAME_BITS` = 26; `G35Protocol.h` includes only `<cstdint>` and `<cstddef>` (no `<cstring>` needed) | Exact slot length for any clock; no magic 26 in the packer | brief 01 |

## Open questions

- Sprint 00 Gate A, C3 part: boot test deferred until a C3 board is available (Michael's decision, 2026-12-04). Run `esp32c3_g35` upload + monitor, check `WLED-AP` and the UI, then mark Sprint 00 `done`. Sprint 01 needs no hardware. Later sprints have C3 gates (02 gate C, 04 gate E, 05 gate F C3 check, 06 spot-check), so a C3 board is needed by Sprint 02.
- Sprint 03: time `G35::appendFrameSlots()` inside `show()` on the ESP32. WLED compiles with `-Os`; consider `WLED_O2_ATTR` on the caller if 63 frames take noticeably longer than the ~0.1 ms estimate (g35-reviewer, Sprint 01).
- Multi-string on a C3 would need a new SPI-based G35 driver (ADR-1 option E). Out of scope unless a C3 multi-string controller is wanted later.

## Session log

<!-- Newest first. Template:
### YYYY-MM-DD: Sprint NN: <short title>
- Did: …
- Verified: <commands run and their results; human-gate observations in the human's words>
- Not verified / assumptions: …
- Next: …
-->

### 2026-12-04: Sprint 01: Protocol core and host tests
- Did: on branch `g35-sprint-01`. Added `wled00/src/WLEDpixelBus/G35Protocol.h` (namespace `G35`: `packFrame`, `slotBytesFor`, `appendFrameSlots`, `Color12`, `mapColor`, `rmtItem`, `slotBit0Word`, `slotBit1Word`, constants) and `tools/g35/host-test/` (`g35_vectors.h` generated, `test_g35_protocol.cpp`, `Makefile`, local `.gitignore`). `appendFrameSlots` ORs one 3-bit pattern per data bit and touches the next byte only when the pattern crosses into it. Carry-over 1 done (CLAUDE.md branch wording).
- Verified: `make -C tools/g35/host-test` with `-Werror`: 12 vector frames, 359 checks, 0 failures. Mutation check: broken copies of the header (wrong byte-spill offset, wrong 0-bit pattern, truncating intensity, no intensity floor, no `maxIntensity` cap, no channel rounding) each make the tests fail. The header compiles with `-Wall -Wextra -Werror` under the firmware toolchains xtensa-esp32-elf-g++ 15.2.0 and riscv32-esp-elf-g++ 15.2.0. `gen_vectors.py` output matches `docs/g35/test-vectors.json`. `pio run -e esp32dev_g35` and `-e esp32c3_g35`: SUCCESS, sizes unchanged from the baseline (nothing includes the header yet).
- Not verified: speed on the ESP32. Estimated at a few hundred cycles per frame (26 loop iterations), so roughly 0.1 ms for 63 frames at 160 MHz; not measured.
- Review: `g35-reviewer` found no blocking issues (its own mutation check caught all 8 mutations). Fixed: valid `ticksPerSlot` range documented (2..0x7FFF), `FRAME_BITS` comment, decisions table order. Deferred to Sprint 03: on-target timing of `appendFrameSlots` (Open questions). Ignored: no AI marker in `Makefile`/`.gitignore` (not C++), `CXX ?= g++` (harmless).
- API skim: Michael ran `/sprint-close` without asking for renames and approved the close ("yes"), so the `G35::` names stand.
- Next: Sprint 02 (hardware spike). Sprint 01 PR description follows carry-over 2.

### 2026-12-03: Sprint 00: Setup and baseline builds
- Did: worked on branch `g35-sprint-00` (one branch per sprint, as Michael asked). Installed PlatformIO 6.2.0 in the cloud container. Ran the web UI build and both G35 firmware builds. Recorded the baseline sizes.
- Verified: toolchain git 2.43.0, node v22.23.5, python 3.13.18, g++ 13.3.0, pio 6.2.0. `pio project config` lists `esp32dev_g35`, `esp32dev_g35_debug`, `esp32c3_g35` and `esp32c3_g35_debug`, all with `-D WLED_ENABLE_G35`. `npm ci && npm run build && npm test`: 16/16 pass. `pio run -e esp32dev_g35` and `pio run -e esp32c3_g35`: SUCCESS. `build_output/release/` has `WLED_17.0.0-devV5_ESP32_G35.bin` and `WLED_17.0.0-devV5_ESP32-C3_G35.bin`. The kit was already committed on `g35` (a360e82), `platformio_override.ini` included.
- Cloud-container notes: the tasmota platform sets `SSL_CERT_FILE`/`REQUESTS_CA_BUNDLE` to its own penv certifi bundle, so toolchain downloads fail TLS behind the agent proxy until the proxy CA is appended to `~/.platformio/penv/.../certifi/cacert.pem`. The PlatformIO registry (`api.`/`dl.registry.platformio.org`) had to be allowed; a personal cloud environment "WLED" now allows them.
- Gate A (ESP32-DevKitC, WROOM-32U): Michael built and flashed `esp32dev_g35` on his Mac (PlatformIO in a Python 3.14 venv; the tasmota platform rejects Python outside 3.10–3.14). Upload `[SUCCESS]`, chip ESP32-D0WDQ6 rev v1.0, 4 MB flash. Same sizes as the cloud build (RAM 86,888 B, flash 1,334,851 B). Serial log: `rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)` … `entry 0x40080554`, then `Ada` (WLED's Adalight greeting at the end of `setup()`), no crash.
- Gate A result, ESP32: asked whether `WLED-AP` appears and `http://4.3.2.1` loads, Michael reported: "Yes, both appear to work."
- Gate A result, C3: not tested. Michael: "I still need to test the C3 but don't have one to test atm. Would like to proceed with the next sprint but will follow back on this when I get another C3 to test against." The `esp32c3_g35` build itself is verified.
- Not verified: C3 boot, serial output and the `ARDUINO_USB_CDC_ON_BOOT` setting.
- Next: Sprint 01 (protocol core and host tests), with Michael's OK to go ahead while the C3 boot test waits for hardware.
