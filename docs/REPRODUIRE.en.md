# Build the MCZ pellet stove remote step by step

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](REPRODUIRE.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](REPRODUIRE.md)

The goal is to control an MCZ pellet stove with an ESP32 and a CC1101 radio module while keeping or replacing the original remote.

Allow one day for hardware setup and capture, and a few days to validate each function on the stove.

> **Safety.** A pellet stove is a heating appliance. **Be present** for your first transmission tests and test one function at a time, starting with power on and off. Check the fans by ear and the flame by sight. Never let an automation start the stove unattended until it has been thoroughly tested. This project is unaffiliated with the manufacturer and may be incompatible with your model.

## 1. Hardware

| Quantity | Item | Notes |
|---|---|---|
| 1 | **ESP32 DevKit** (ESP32-WROOM-32, 4 MB) | [Photo](photos/materiel/esp32-devkit.jpg) |
| 1 | **433/434 MHz CC1101 module** (E07-M1101D type, with antenna) | Radio module. Check that it is the 433 MHz model and has an antenna. Power it with **3.3 V only** |
| 6–8 | Female-to-female Dupont wires | Secure them with tape or solder. Loose wires caused RF noise and dropouts |
| 1 | **DHT22** sensor (three-pin module) | For replacement mode only (thermostat) |
| 1 | 5 V USB power supply | |
| Optional | Raspberry Pi (or any server with Apache + PHP + SQLite) | For the web app, timers and history |
| — | Original **MAX LCD** remote | Required to capture the address |

| ESP32 DevKit | CC1101 module and antenna | Both modules |
|---|---|---|
| <img src="photos/materiel/esp32-devkit.jpg" width="230" alt="ESP32 DevKit"> | <img src="photos/materiel/cc1101-avec-antenne.jpg" width="230" alt="CC1101 module and antenna"> | <img src="photos/materiel/esp32-et-cc1101.jpg" width="230" alt="ESP32 and CC1101 modules"> |

The CC1101 above is shown from the chip side. Here is the underside.

![Underside of the CC1101](photos/materiel/cc1101-vu-de-dessous.jpg)

## 2. Wiring the ESP32 and CC1101

The CC1101 communicates over SPI. **GDO0** carries raw data. It is an **output** on the CC1101 during reception and an **input** during asynchronous transmission.

| CC1101 | ESP32 | Role |
|---|---|---|
| VCC | 3V3 | Power (3.3 V, **never 5 V**) |
| GND | GND | Ground |
| SCK | GPIO 18 | SPI clock |
| SI (MOSI) | GPIO 23 | SPI |
| SO (MISO) | GPIO 19 | SPI |
| CSN | GPIO 5 | Chip select |
| GDO0 | GPIO 4 | Raw data (asynchronous OOK) |
| GDO2 | Unconnected | Unused |

**Seven wires are enough** (VCC, GND, SCK, MOSI, MISO, CSN and GDO0). GDO2 is optional.

For the DHT22 in replacement mode, connect `-` to GND, `OUT` to **GPIO 25** and `+` to **GPIO 26**. The CC1101 already uses the ESP32’s 3V3 pin. The sensor draws less than 2 mA, so it can be powered from GPIO 26 driven high at 3.3 V. That also allows the firmware to cycle its power if it freezes.

Wire colors used in the photos

![Wire color table](photos/cablage/tableau-des-fils.png)

CC1101 pins are numbered 1–8, with pin 1 at the bottom left when viewed from the chip side.

![CC1101 pinout](photos/cablage/cc1101-cablage-annote.jpg)

ESP32 pins used in the build

![ESP32 pinout](photos/cablage/esp32-cablage-annote.jpg)

Complete wiring

![Overall wiring view](photos/cablage/vue-ensemble-cablage.jpg)

> The photos show a GDO2 wire from CC1101 pin 8 to D16. You can leave it disconnected.

### Where to put the ESP32

Set it within range of both Wi-Fi and the stove’s radio. A transmission test succeeded at 7 m through walls. To receive the original remote, place the ESP32 close enough to it to reach the −70 dBm trigger threshold. Secure the wires to avoid RF noise.

## 3. Software

- **Arduino CLI** or Arduino IDE with the **esp32 3.3.x** core. Select “ESP32 Dev Module”.
- Compile from the command line with the following command.

  ```
  arduino-cli compile --fqbn esp32:esp32:esp32 firmware/etape9_emission
  ```
- Python 3 for capture analysis and table generation.
- Apache, PHP 8 and the SQLite extension for the web app. A Raspberry Pi works.

## 4. Step A — Find the frequency

1. Upload a receiver sketch (the receive portion of `etape9_emission.ino` or a small program that reads the CC1101’s `RSSI`).
2. Sweep from 433.0 to 435.0 MHz in 50 kHz steps while pressing a remote button. RSSI rises at the correct frequency. This remote uses **434.5 MHz** (rather than 433.92 MHz), as confirmed by its manual.
3. The modulation is **OOK** (`MDMCFG2 = 0x30`). 2-FSK produces only noise.

Receive settings (see `regleFrequence` and `configReception` in the firmware) are `MDMCFG4 = 0x58`, `MDMCFG3 = 0x22`, `MDMCFG2 = 0x30`, `PKTCTRL0 = 0x32` (asynchronous serial mode), `IOCFG0 = 0x0D` (received data on GDO0), `FREND0 = 0x10` and `MCSM0 = 0x14`. The frequency word is `FREQ = f / (26 MHz / 2^16)`.

## 5. Step B — Capture the pulses

When RSSI exceeds −70 dBm, the firmware starts recording the duration of each high and low level on GDO0 using edge interrupts. One remote transmission yields about 630 level changes.

Expect a 422 µs unit, a three-unit high sync pulse, five repeats and 4.6 ms of silence. See the [example raw capture](captures/journal_captures_brutes.txt).

## 6. Step C — Decode the frames

Follow the [protocol reference](PROTOCOLE.en.md). Decode biphase mark into seven 12-bit blocks, then use cumulative XOR to recover nine data bits, odd parity and `11`. Correct parity and the `11` ending on each block confirm the decoding.

Record blocks 1–3. They form **your remote’s address**. Set `MCZ_M1`, `MCZ_M2` and `MCZ_M3` in `mcz_decode.h`.

## 7. Step D — Identify the fields if your stove differs

If the tables in `mcz_tables.h` fail to reproduce your frames, repeat the measurements.

1. Change **one remote setting at a time** (flame 1→2→3…, a fan, mode, etc.) and capture each frame.
2. Record the values on the display alongside each capture.
3. For each pair where only one setting differs, calculate the XOR difference of the `x` bits and of the `y` bits.
4. Verify that `y` is XOR-linear in `x` with `analyse/lin.py`.
5. Generate your own tables with `analyse/gen_tables.py` and use them in place of `mcz_tables.h`.

Capture at least flame levels 1–5, each fan at levels 0–5 and AUTO, MAN, AUTO, ECO and off, and one frame with the flag set to 0 (an automatic AUTO transmission).

## 8. Step E — Validate offline

At startup the firmware runs the **self-test** in `mcz_autotest.h` on 12 pairs: real frame A → changed field → real frame B. Expect 12/12. Add your own pairs to validate your tables before transmitting.

## 9. Step F — First transmission test

1. Leave `EMISSION_AUTORISEE` set to `false` in `secrets.h` until every self-test passes.
2. Set it to `true`. Test **power on and off** first, with the stove in sight and the ESP32 a few meters away.
3. Test one flame setting next, then one fan setting by listening for the change.

Transmit settings are `MDMCFG4 = 0xF6`, `MDMCFG3 = 0x83` (about 2.4 kbaud), `MDMCFG2 = 0x30`, `PKTCTRL0 = 0x32`, `IOCFG0 = 0x2E` (GDO0 becomes an **input** for outgoing data), `FREND0 = 0x11` and `PATABLE = {0x00, 0xC0, …}`. In OOK, entry 0 is off and entry 1 is on (0xC0 is roughly full power). Pulse durations are replayed with `digitalWrite` on the GDO0 line and microsecond delays. The firmware rejects transmissions less than three seconds apart.

A transmission contains five repeats of 189 units with 4,586 µs of silence between them. It uses the **original remote’s address** and flag `x9 = 1` so the stove beeps on receipt.

## 10. Step G — Set up the server and web page

See the [server setup guide](SERVEUR.en.md). Without a server, the firmware can still serve its own [fallback page](MODE_SECOURS.en.md).

## 11. Step H — Keep or replace the original remote

- In **Avec télécommande** (With remote) mode, leave the original batteries in place. The ESP32 listens to the remote and changes **only one field** of the **last frame** when sending a command. The original remote sends its full state every time. If the app ignores what the remote does, pressing a fan button can restore an old flame level. The firmware compares each remote frame with the previous one, applies the changed fields to the app state and retransmits the full result a second later.
- In **Remplacement** (Replacement) mode, **remove the batteries from the original MCZ remote** so the ESP32 alone handles temperature regulation using the DHT22. See the [AUTO, ECO and NO AIR rules](PROTOCOLE.en.md). The remote can send commands without a button press. Each signal it sends pauses the ESP32 thermostat for 30 minutes if the ESP32 receives it.

## 12. Validation checklist

| Test | Expected result |
|---|---|
| Startup self-test | 12/12 |
| Power on/off from the web page | Stove responds and beeps |
| Flame levels 1–5 in MAN | Power changes |
| Fans 0–5 and AUTO | Fan noise changes |
| Change on the remote | App updates that setting while preserving the others |
| NO AIR mode | Fans shut off after five minutes |
| ECO mode | Automatic shutdown at setpoint, restart at setpoint − 2 °C |

See [troubleshooting and lessons learned](PIEGES.en.md).
