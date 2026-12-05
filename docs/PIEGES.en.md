# Troubleshooting and lessons learned

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](PIEGES.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](PIEGES.md)

## Radio

- **Wrong frequency.** Use 434.5 MHz. Testing at 433.92 MHz missed the signal. The correct frequency was found by checking RSSI while pressing the remote.
- **2-FSK produces noise.** Use OOK.
- **Trigger threshold.** At −45 dBm the remote was only detectable at 20 cm. −70 dBm works at a reasonable distance.
- **Spurious pulses (< 150 µs).** These flip the apparent polarity. Merge the pulse into the next one and try both polarities.
- **Truncated frame endings.** The last bit of block 7 is often cut off. Set it to 0 if the block contains 11 bits. Exclude captures with damaged endings from frame construction. A single truncated capture initially caused 23 apparent inconsistencies.
- **Misplaced or loose wires.** An incorrectly connected or loose Dupont wire caused constant RF noise and unreadable captures. **Restart** the ESP32 after reconnecting it. Secure the wires (with tape or solder) and put the ESP32 in its final location before assessing reliability.
- **Transmission interval.** Leave at least three seconds between transmissions. The server spaces commands four seconds apart.

## Protocol

- **The remote sends its full state in every frame.** If the app sets flame level 3 and the remote still has level 1, pressing a fan button on the remote restores flame level 1. Merge the states by comparing with the previous frame, applying the changed fields and retransmitting the whole state.
- **No beep from the stove on app commands.** The `x9` user-action flag is 1 on a button press and 0 during automatic thermostat transmissions. Setting it to 1 restores the beep.
- **NO AIR.** The remote sends a silent frame with all three fans at 0 after five minutes. This is what shuts off the fans.
- **ECO.** A flame-level-0 frame stops the stove, and a flame-level-3 frame restarts it. One recorded “stop” frame turned out to be a reception error. Confirm against a second frame, which the remote retransmits.
- **AUTO.** The signal carries neither the setpoint nor the measured temperature. The transmitted power is a maximum and the stove modulates on its own. Fan settings limit the maximum flame level (Comfort Air uses the sum of the fan levels divided by two).
- **The stove transmits nothing.** The app displays what was received or sent. It cannot determine the stove’s actual state or detect button presses on the stove’s emergency panel.
- **After an ESP32 restart**, the ESP32 has no initial frame. The server supplies the last known state so that the ESP32 can rebuild a base frame.
- **Check the manual before interpreting icons.** The moon icon means NO AIR. SLEEP is the setting for a shutdown time.

## Network and server

- **“Pi injoignable” (Pi unreachable).** Weak Wi-Fi (−70 dBm or lower) and loose wires caused the dropouts. After fixing them, there were zero failures across 1,085 calls at −30 dBm. Automatic retries at 1.5 and 3 seconds remain in place.
- **Arduino’s `WebServer` handles one client at a time.** Use `esp_http_server` instead.
- **Keep the SQLite database outside the web root** to prevent downloads.
- **The CC1101 uses the ESP32’s 3V3 pin.** Power the DHT22 from a GPIO.
- **The DHT22 can freeze** (once for four hours). Allow the firmware to cycle its power.
- **Serial port busy during upload.** A logging program was left running with the port open.
- **Browser cache.** Append `?v=2` to the URL to force a reload during testing.

## Interface

- **Touch sliders** missed quick taps on phones. Large level buttons replaced them.
- **`cqw`.** On the container element itself, `cqw` is resolved against the viewport width. Wrap the control panel with a separate container.
- **Older browsers** such as Chrome 64 lack `AbortController`, `cqw`, `min()`, `clamp()` and flexbox `gap`. See [fallback mode](MODE_SECOURS.en.md).
- **HTTPS certificate.** Old phones may reject a newer certificate (`ERR_CERT_AUTHORITY_INVALID`). Use local HTTP.
- **A hyphen typed in place of a dot** can produce a “site unreachable” error. Check the address before troubleshooting the network.
