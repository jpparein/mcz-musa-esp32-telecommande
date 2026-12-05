# Project log

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](JOURNAL.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](JOURNAL.md)

The project timeline covers mostly November 16–19, 2026 and was updated as the work progressed. There are no secrets here.

## 1. Goal

Control an MCZ pellet stove (Musa Comfort Air 2.0) from a phone, PC or tablet.

- **Mode A, with the original remote**. The app and the original remote work alongside each other.
- **Mode B, replacement**. The ESP32 acts as the thermostat, with a temperature sensor and schedules, if the original remote fails or is unavailable.

## 2. Milestones

| # | Step | What happened |
|---|---|---|
| 1 | Listen | Pressing the remote reveals the frequency (434.5 MHz) |
| 2 | Record | Measure the duration of every signal pulse |
| 3 | Decode | Work out how the bits are encoded and grouped into seven blocks |
| 4 | Interpret | Change one setting at a time to see which bits represent flame level, fans and mode |
| 5 | Integrity check | Discover that XOR operations produce the final two blocks, making it possible to generate any frame |
| 6 | Verify | Compare generated frames with real captures. They all match |
| 7 | Transmit | The stove responds to its first real command |
| 8 | Build the app | Add a web page, command queue, timers and schedules |
| 9 | Run alongside the remote | The app and remote stop overwriting each other’s settings |
| 10 | Replace the remote | Implement the ESP32 thermostat with AUTO, then NO AIR, then ECO, validated on November 19 |
| 11 | Add fallback control | Give the ESP32 its own page and Wi-Fi network for server outages |
| 12 | Improve reliability | Address network dropouts through better signal, secured wiring and automatic restart |

See [the protocol reference](PROTOCOLE.en.md) and [lessons learned](PIEGES.en.md) for the technical details.

## 3. Real-world test results

| Test | Result |
|---|---|
| Receive commands from the original remote and display them on the web page | Passed |
| Fans, flame and power from the app | Passed |
| Stove beeps for app commands | Passed after correcting the flag |
| Operation alongside the original remote | Passed after merging states |
| ESP32 AUTO thermostat | Passed (tracks the setpoint) |
| ESP32 NO AIR | Passed (fans shut off after 5 minutes) |
| ESP32 ECO | Passed (shuts down at 20 minutes, restarts at setpoint − 2 °C) |
| TIMER mode on the original remote | Still undecoded |

## 4. Future ideas

- An in-room touchscreen for standalone control.
- Show ECO standby in the app.
- Decode TIMER mode.
