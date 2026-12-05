# ESP32 firmware

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](FIRMWARE.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](FIRMWARE.md)

The Arduino sketch is in `firmware/etape9_emission/`. Use the `esp32` 3.3.x core and select “ESP32 Dev Module”.

## Configuration

1. Copy `secrets.example.h` to `secrets.h` in the same directory. **Never publish `secrets.h`**. It is listed in `.gitignore`.
2. Fill in `WIFI_NOM`, `WIFI_MOT_DE_PASSE` (2.4 GHz Wi-Fi), `PI_ADRESSE` (fixed server address), `PI_JETON` (from `token.txt`, also used as the OTA password), `EMISSION_AUTORISEE` and `AP_MDP` (fallback Wi-Fi, at least eight characters).
3. After capturing **your remote’s address**, set `MCZ_M1`, `MCZ_M2` and `MCZ_M3` in `mcz_decode.h`. See the [build guide](REPRODUIRE.en.md).
4. Compile and upload over USB the first time.

   ```
   arduino-cli compile --fqbn esp32:esp32:esp32 firmware/etape9_emission
   arduino-cli upload  --fqbn esp32:esp32:esp32 -p COM5 firmware/etape9_emission
   ```
5. Subsequent updates use Wi-Fi and `espota.py`, supplied with the ESP32 core. Use the token as the OTA password.

Flash usage is about 90% with the default partition layout (two 1.25 MB slots and 1.4 MB of unused SPIFFS space). If you add features, switch to a layout with more application space and less SPIFFS space. Changing the layout requires uploading over USB.

## Files

| File | Role |
|---|---|
| `etape9_emission.ino` | Main program for the radio, thermostat, network, OTA and sensor |
| `mcz_decode.h` | Converts pulses to frames (biphase mark, blocks, parity and fields) |
| `mcz_tables.h` | Integrity-check tables. See the [RF protocol](PROTOCOLE.en.md) |
| `mcz_emission.h` | Builds frames by changing a field, recalculating the check and regenerating pulses |
| `mcz_autotest.h` | 12 pairs of real frames for the startup self-test |
| `secours.h`, `secours_page.h` | [Fallback Wi-Fi and web page](MODE_SECOURS.en.md) |
| `secrets.example.h` | Template for `secrets.h` |

## Architecture

- **Core 1** runs the main loop, interrupt-driven RF reception on GDO0 (edge timing), triggering at −70 dBm RSSI, decoding, thermostat and transmission.
- **Core 0** runs the network task (server calls with retries) and the fallback web server (`esp_http_server`, with concurrent connections).
- A **dedicated task** handles OTA updates.

## Reception and transmission

- Reception uses `configReception()`. When `lireRSSI() > SEUIL_RSSI`, it records up to 3,000 level changes. `mcz_decode.h` decodes the signal, trying both polarities.
- Transmission uses `emettreDurees()`. It switches the CC1101 to asynchronous OOK transmission, sets the ESP32 pin connected to GDO0 as an output, replays the pulse timings and returns to receive mode. This function runs only when `EMISSION_AUTORISEE` is true.
- Frame construction in `mcz_emission.h` starts with the `x`/`y` bits of the last known frame. `mcz_changer()` applies the new field value and its check delta, `mcz_drapeau()` sets the user-action flag, `mcz_mots_depuis()` generates raw blocks, `mcz_unites()` produces the unit stream and `mcz_durees()` converts it into timings in µs with five repeats.
- **Merging remote and app settings.** The ESP32 keeps the desired state. When the original remote transmits, the ESP32 compares its frame with the previous one, applies only the changed fields to the desired state and transmits the complete result.

## Thermostat (replacement mode)

The thermostat reproduces the remote’s behavior.

- **AUTO.** If the setpoint is above the integer part of the measured temperature, increase power by one level per minute up to 5. Otherwise reduce it by one level per minute down to 1. Resend the frame every 20 minutes with the flag set to 0 (no beep). If the sensor stops responding, keep the last power level. After hearing the original remote, wait 30 minutes before transmitting.
- **ECO.** Runs like AUTO. After 20 minutes at the setpoint, send flame level 0 (standby). Restart at flame level 3 when the temperature reaches setpoint − 2 °C and at least five minutes have passed since shutdown.
- **NO AIR.** Send an AUTO frame at flame level 1 (with a beep), then send a silent frame with all three fans at 0 five minutes later. Restore the previous settings when leaving NO AIR.
- The ESP32 fetches the setpoint and operating mode from the server every 15 seconds and stores them in flash so it can keep working without the server or Wi-Fi.

## DHT22 sensor

Read directly without a library (40 bits and a checksum). Readings outside 0–45 °C and jumps greater than 3 °C are discarded. The firmware takes the median of the last five readings and reports it every 30 seconds. A GPIO powers the sensor. After 12 unanswered attempts (about one minute), the firmware cycles its power. This was added after the sensor once froze for four hours.

## Logs and diagnostics

The ESP32 sends its log to the server (“Journal” card under “Réglages”). Useful entries include restarts, Wi-Fi disconnections and reconnections with signal strength in dBm, “Pi injoignable” with error code and duration, outgoing commands, thermostat activity and network diagnostics (lines starting with `CH …`).

## Common mistakes

- Store credentials in `secrets.h` and keep them out of source control.
- Use `esp_http_server` when slow or unresponsive clients need to be handled concurrently. Arduino’s `WebServer` handles a single connection, so one unresponsive client can block it.
