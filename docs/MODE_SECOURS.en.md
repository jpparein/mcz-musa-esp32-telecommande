# Fallback mode for standalone stove control

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](MODE_SECOURS.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](MODE_SECOURS.md)

If the server, router or home Wi-Fi goes down, the ESP32 can still control the stove through its own web page and Wi-Fi network.

## Fallback page

Open `http://ESP32-ADDRESS/` to control power, mode (MAN / AUTO / ECO), setpoint, flame, fans and night mode (NO AIR). The layout matches the web app’s remote and runs as a single self-contained page (`secours_page.h`).

## Dedicated Wi-Fi network “Poele-MCZ”

- Password is `AP_MDP` in `secrets.h` (at least eight characters).
- Start it by **holding BOOT for three seconds**. It also starts automatically if home Wi-Fi is unavailable for 30 seconds at startup.
- Open `http://192.168.4.1/`, the standard ESP32 access point address.
- The access point uses **channel 1** and supports up to four clients.
- **Captive portal.** The phone opens the page automatically when it joins the network. This uses DHCP option 114 (“captive portal”), enabled by `WiFi.AP.enableDhcpCaptivePortal()` (ESP32 core ≥ 3.3, ESP-IDF ≥ 5.4.2), so the ESP32 requires **no DNS server**. On older devices that lack support for this option (roughly pre-Android 11), open the address manually.

## Status light (blue LED, GPIO 2)

| LED | Meaning |
|---|---|
| Off | Normal operation |
| One flash every three seconds | Server unreachable |
| Fast blinking | Searching for Wi-Fi |
| Slow blinking | Fallback mode active |

## Security

- Wi-Fi settings and the server address can be changed **only through fallback Wi-Fi** and are stored in ESP32 memory.
- Commands require the `X-Secours` header, so an arbitrary web page open in the browser cannot send them.
- Every command uses the same frame builder as commands from the app.

## Older browser compatibility

The fallback page supports **Chrome 64** on older Android devices. It avoids `AbortController`, `cqw`, `min()`, `clamp()` and flexbox `gap`. Fallback declarations precede modern equivalents, `grid-gap` supplements `gap`, JavaScript computes the scaling unit when `cqw` is unavailable, and a `vieux` class adds margins where flexbox `gap` is unsupported.

## Web server implementation

The ESP32 uses ESP-IDF’s `esp_http_server`. It supports five concurrent connections, automatically purges the oldest idle connection, uses a four-second receive timeout and a five-second send timeout, and runs on core 0 with an 8 KB stack. Arduino’s `WebServer` handles one connection at a time, so a browser that opens a connection without sending data blocks all other clients.
