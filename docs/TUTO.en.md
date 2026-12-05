# How we reverse-engineered the MCZ pellet stove RF protocol

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](TUTO.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](TUTO.md)

This tutorial explains the method so you can apply it to this stove or another stove or device with a 433 MHz remote. To replicate the project, follow the [build guide](REPRODUIRE.en.md). For exact values, see the [protocol reference](PROTOCOLE.en.md).

> Frame decoding was done with help from Claude Code (Anthropic’s AI assistant). The author made the captures and ran all real-world tests.

## How it works

An RF remote transmits frames. Once you can record, understand and generate them, an ESP32 can act as the remote. There are four steps.

1. **Listen** to find the frequency and modulation.
2. **Record** the durations of the high and low signal levels.
3. **Decode** the bits, structure, fields and integrity check.
4. **Transmit** by building and replaying a valid frame.

| MAX LCD remote | Display on | Backlight |
|---|---|---|
| <img src="photos/telecommande/telecommande-mcz-max-lcd.jpg" width="230" alt="MAX LCD remote"> | <img src="photos/telecommande/telecommande-mcz-allumee.jpg" width="230" alt="Remote display on"> | <img src="photos/telecommande/telecommande-mcz-retroeclairage.jpg" width="230" alt="Backlit remote display"> |

## 1. Frequency and modulation

The remote manual gives 434.5 MHz. The CC1101’s RSSI confirms it. When a button is pressed, the received signal level rises at the correct frequency. Testing 2-FSK yields only noise. The modulation is **OOK**.

## 2. Record the pulses

In asynchronous serial mode (`PKTCTRL0 = 0x32`), the CC1101 outputs the raw demodulated signal on GDO0. The ESP32 measures the time between edges. A histogram shows three groups at **about 422, 843 and 1,265 µs**, corresponding to one, two or three times the base unit.

## 3. Decode the bit encoding

1. **Biphase mark** has a transition at every bit boundary and an extra midpoint transition for a `1`. Each bit takes two units.
2. A three-unit **sync pulse** precedes each 12-bit block. Seven blocks make a frame, which is repeated five times.
3. A **cumulative XOR** turns each 12-bit block into nine data bits, one odd-parity bit and `11`. Valid parity and a valid `11` ending across every block and frame confirm the result.
4. The first three blocks never change. They hold the remote’s **address**.

## 4. Work out what the bits mean

Change **one setting at a time**. Write down what the remote displays and capture the frame. After about 30 captures, compare frames in pairs. The changing bits belong to the setting you changed.

This identified fan 1 (three bits), flame (three bits), mode (three bits), a flag and fans 2 and 3 (four bits each), with fixed XOR offsets such as `⊕ 2` and `⊕ 5`.

## 5. Solve the integrity check

The 18 bits in blocks 6 and 7 change whenever a setting changes. No simple sum or parity rule worked. The breakthrough was testing whether **each check bit is an XOR of state bits**. Gaussian elimination over the two-element field (`analyse/lin.py`) confirmed this, with rank 14 for 19 unknowns in the initial frames. In practice, *a given field change always produces the same check delta*. A table of differences per field (`mcz_tables.h`) is enough to generate frames without the full formula.

For verification, **predict** a frame for a setting that has never been captured, then press the remote button and compare. The frames match bit for bit.

## 6. Build a frame

Start with the last real frame. Change **one field**, apply the check delta, recompute parity and cumulative XOR, then regenerate the pulses (sync, biphase mark, five repeats and 4,586 µs of silence). Replay the timings on GDO0 with the CC1101 in OOK transmit mode.

Validate **offline** before transmitting. All 156 reconstructed setting changes matched the corresponding real frames. The ESP32 replays 12 of these cases at startup.

## 7. Observe when the remote transmits

The timing of the remote’s transmissions matters as much as the frame contents.

- In AUTO, **the remote acts as the thermostat**. It raises or lowers power by one level per minute by comparing setpoint and temperature. The signal carries no setpoint.
- In ECO, the remote sends a flame-level-0 frame after 20 minutes at the setpoint and restarts the stove at setpoint − 2 °C.
- In NO AIR, the remote sends a frame to turn off the fans five minutes after activation. The stove needs this command to shut off the fans.

The ESP32 follows these rules using a temperature sensor when it replaces the remote.

**When switching to “Remplacement” (Replacement), remove the batteries from the original MCZ remote.** It can still send commands to the stove without a button press. Every received signal from the remote pauses the ESP32 thermostat for 30 minutes. In “Avec télécommande” (With remote) mode, leave the batteries in place.

| On-screen remote (AUTO) | ECO mode | Night mode (NO AIR) |
|---|---|---|
| <img src="photos/application/telecommande-ecran-auto.jpg" width="230" alt="On-screen remote in AUTO mode"> | <img src="photos/application/telecommande-eco.jpg" width="230" alt="ECO mode"> | <img src="photos/application/mode-nuit-no-air.jpg" width="230" alt="NO AIR night mode"> |

## 8. Use the remote and app together

See [step H in the build guide](REPRODUIRE.en.md#11-step-h--keep-or-replace-the-original-remote). The remote sends its full state each time, so the ESP32 needs to merge the changed fields.

## 9. Apply the method to another device

1. Find the frequency and modulation from RSSI and the manual.
2. Plot a histogram of pulse durations to find the base unit.
3. Identify the encoding (biphase mark, Manchester, PWM, etc.). The right encoding gives blocks of constant length and a stable structure.
4. Look for parity and fixed patterns at the ends of blocks.
5. Change one setting at a time and log all captures in a table.
6. Test XOR linearity of the check before looking for a formula.
7. Validate offline, then transmit one command whose effect is easy to observe.

## Photos

[Hardware](photos/materiel) · [Wiring](photos/cablage) · [Remote](photos/telecommande) · [Web app](photos/application).
