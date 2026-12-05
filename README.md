# MCZ pellet stove Wi-Fi remote control with ESP32 and CC1101

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](README.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](README.fr.md)

> **A newer version is available** in [mcz-musa-crowpanel](https://github.com/jpparein/mcz-musa-crowpanel). Its wall-mounted touchscreen controls the stove directly over RF, even without a router or internet connection.

Control an **MCZ Musa / Club Comfort Air 2.0 pellet stove** (MAX LCD remote, 434.5 MHz) from a phone, PC or tablet with an ESP32 and a CC1101 radio module. You can keep the original remote or replace it.

As far as we know, **the RF protocol for these stoves had never been documented**. This repository explains the frame structure, fields, integrity check, lookup tables and AUTO, ECO and NO AIR behavior. It includes all the code needed to reproduce the protocol.

| MCZ MAX LCD remote | ESP32 + CC1101 | Web app | On-screen remote |
|---|---|---|---|
| <img src="docs/photos/telecommande/telecommande-mcz-max-lcd.jpg" width="190" alt="MCZ MAX LCD pellet stove remote"> | <img src="docs/photos/materiel/esp32-et-cc1101.jpg" width="190" alt="ESP32 and CC1101 RF module"> | <img src="docs/photos/application/accueil-temperature.jpg" width="190" alt="Pellet stove web app"> | <img src="docs/photos/application/telecommande-ecran-auto.jpg" width="190" alt="On-screen pellet stove remote in AUTO mode"> |

## Features

- Power on and off, flame level (1–5), three fans (0–5 or AUTO), and MAN, AUTO, ECO and NO AIR modes.
- Countdown timer (for example, turn off in two hours) and weekly scheduling.
- Works **alongside** the original remote, with settings synchronized between the two, or **replaces** it with an ESP32 thermostat and DHT22 temperature sensor.
- Installable progressive web app (PWA) for phones and a fallback control page hosted by the ESP32, with its own Wi-Fi network and captive portal.
- Over-the-air firmware updates (OTA) over Wi-Fi.

## Getting started

| If you want to… | Read |
|---|---|
| understand the reverse-engineering method and apply it to another device | [RF reverse-engineering tutorial](docs/TUTO.en.md) |
| build the project step by step | [ESP32 and CC1101 build guide](docs/REPRODUIRE.en.md) |
| look up frames, fields, integrity-check tables and examples | [MCZ MAX LCD RF protocol](docs/PROTOCOLE.en.md) |
| install the server and web app | [Server and PWA setup](docs/SERVEUR.en.md) |
| understand or compile the firmware | [ESP32 firmware guide](docs/FIRMWARE.en.md) |
| use the ESP32 offline | [Fallback mode](docs/MODE_SECOURS.en.md) |
| avoid known pitfalls | [Troubleshooting and lessons learned](docs/PIEGES.en.md) |
| read the story behind the project | [Project log](docs/JOURNAL.en.md) |

## Repository layout

| Directory | Contents |
|---|---|
| `firmware/etape9_emission/` | Arduino firmware for the ESP32 with RF reception, decoding and transmission, thermostat, fallback mode and OTA |
| `web/` | Web app and PHP + SQLite API for a Raspberry Pi or another Apache + PHP server |
| `analyse/` | Python scripts for decoding, the linear model and table generation |
| `docs/` | Documentation, raw captures and photos |

## Hardware

ESP32 DevKit, 433 MHz CC1101 module with antenna, and seven wires. A DHT22 sensor and a server such as a Raspberry Pi are optional. The hardware costs roughly €15–20 excluding the server. See the [ESP32 and CC1101 wiring diagram](docs/REPRODUIRE.en.md#2-wiring-the-esp32-and-cc1101).

## Status

Tested on an MCZ Musa Comfort Air 2.0 stove for RF reception and transmission, operation alongside the original remote, AUTO thermostat, NO AIR and ECO. The original remote’s TIMER mode has yet to be decoded. Other MCZ models **have yet to be tested**. See [What may differ](docs/PROTOCOLE.en.md#9-what-may-differ-on-your-stove) for compatibility considerations.

Reports from users with other models are welcome.

## Safety notice

A pellet stove is a heating appliance. Test every automation while present and only allow it to start the stove unattended once it has been thoroughly tested. This is a personal reverse-engineering project on hardware owned by the author, with no affiliation with MCZ. “MCZ”, “Musa”, “Club” and “MAX LCD” belong to their respective owners and are used solely to identify compatible hardware. There is no warranty. Use at your own risk.

## How this project was made

Jean-Philippe PAREIN decoded the frames (structure, fields, XOR-linear integrity check and lookup tables) and wrote the code **with help from Claude Code** (Anthropic’s AI assistant). The author recorded the captures and carried out all stove tests and real-world validation on his own hardware.

## Licenses and attribution

- Code (`firmware/`, `web/`, `analyse/`) is under the **MIT** license. See [LICENSE](LICENSE).
- Documentation and photos (`docs/` and this README) are under **CC BY 4.0**. See [LICENSE-DOCS.en.md](LICENSE-DOCS.en.md).

For both, please credit **Jean-Philippe PAREIN** (GitHub: jpparein) and link to this repository.
