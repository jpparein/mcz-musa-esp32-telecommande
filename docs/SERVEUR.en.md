# Server setup for the web app and command queue (Apache + PHP + SQLite)

[![🇬🇧 English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-2456A6?style=for-the-badge)](SERVEUR.en.md) [![🇫🇷 Français](https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-41644A?style=for-the-badge)](SERVEUR.md)

The server is **optional** for stove control. The ESP32 hosts its own [fallback page](MODE_SECOURS.en.md). The server adds the cross-device app, countdown timers, weekly schedules, history and the ESP32 log.

For safety, the server queues requests. The ESP32 polls the queue once per second, transmits the commands and reports the result. Requests older than two minutes expire.

```
browser  --api.php-->  SQLite (command queue, state)  <--esp.php (token)--  ESP32  --RF-->  stove
```

## Preview

| Home | Timer and schedules | New schedule | Settings |
|---|---|---|---|
| <img src="photos/application/accueil-temperature.jpg" width="200" alt="Home"> | <img src="photos/application/minuteur-et-programmes.jpg" width="200" alt="Timer and schedules"> | <img src="photos/application/nouveau-programme.jpg" width="200" alt="New schedule"> | <img src="photos/application/reglages-mode-de-fonctionnement.jpg" width="200" alt="Settings"> |

## Installation

1. Use Apache 2 and PHP 8 with the `pdo_sqlite` and `mbstring` extensions. Tested on a Raspberry Pi running Debian.
2. Copy the contents of `web/` into a directory on the site, for example `/var/www/html/poele-mcz/`.
3. Create the **data directory outside the web root** to prevent users from downloading the database, and give the web server access.

   ```
   sudo mkdir -p /home/UTILISATEUR/poele-mcz-data
   sudo chown www-data:www-data /home/UTILISATEUR/poele-mcz-data
   sudo chmod 750 /home/UTILISATEUR/poele-mcz-data
   ```
4. Create a shared token (a long random string).

   ```
   openssl rand -hex 24 | sudo tee /home/UTILISATEUR/poele-mcz-data/token.txt
   ```

   Put the **same** token in `secrets.h` as `PI_JETON`. It also serves as the OTA update password.
5. In the PHP files, update `$dossier` (set to `/home/rpi/poele-mcz-data` in the author’s code) to your data directory.
6. SQLite creates the tables automatically on the first request.
7. Open `http://SERVER-ADDRESS/poele-mcz/`. After the ESP32 starts, the status indicator should read “ESP32 connecté” (ESP32 connected).

The app can be installed on a phone using the manifest and service worker (`manifest.webmanifest`, `sw.js`). On iPhone, use Safari → Share → Add to Home Screen.

> The page has no password. Anyone on the local network can control the stove. Add authentication before exposing it to the internet.

## Files

| File | Role |
|---|---|
| `index.html` | Home page with state, temperature and controls |
| `telecommande.html` | On-screen remote with LCD, buttons and TIMER panel |
| `reglages.html`, `reglages_api.php` | Operating mode, ESP32 log and appearance |
| `aide.html` | Plain-language help on MAN, AUTO, ECO and more for other household members |
| `apprentissage.html`, `apprentissage*.php` | Recording tool used to study AUTO mode |
| `api.php` | Public API for the browser |
| `esp.php` | Token-protected ESP32 API |
| `planning.php` | Timers and schedules, processed when the ESP32 polls the queue |
| `mode.js`, `theme.js`, `sw.js`, `manifest.webmanifest`, `icons/` | Other app resources |

## ESP32 API (`esp.php?action=…`)

All actions use **POST** with the `X-Token: <token>` header and a JSON body. Responses are JSON.

| Action | Body | Result |
|---|---|---|
| `ping` | — | ESP32 heartbeat |
| `trame` | `{mode, marche, flamme, vent1, vent2, vent3}` | Reports a decoded frame from the remote |
| `mesure` | `{t, h}` | Reports DHT22 temperature (0–45 °C) and humidity |
| `etat` | — | Provides the desired state (last known state, setpoint, operating mode, `nuit`) |
| `journal` | `{l:[{m, a}]}` | Reports ESP32 log lines (latest 500 retained) |
| `thermo` | `{actif, puissance, raison}` | Reports thermostat activity |
| `commande` | — | Returns the **oldest pending command** (`{id,type,valeur}`) or `{}`. Also processes timers and schedules |
| `fait` | `{id, statut}` | Reports `envoyee`, `echec` or `ignoree` |

Command types are `marche` (`on`/`off`), `mode` (`MAN`/`AUTO`/`ECO`), `flamme`, `vent1`, `vent2` and `vent3`.

Commands that stay in progress for more than 30 seconds are marked failed. The queue spaces transmissions at least four seconds apart (the ESP32 rejects intervals shorter than three seconds). Requests older than two minutes are ignored.

## Web app API (`api.php?action=…`)

Send POST requests with the `X-Requested-With: poele` header for basic protection against cross-site requests.

`etat`, `commande`, `minuteur`, `minuteur_annuler`, `programme_enregistrer`, `programme_actif`, `programme_supprimer`, `annuler`.

## SQLite tables

| Table | Contents |
|---|---|
| `etat` | Key/value pairs such as `poele`, `mode`, `flamme`, `vent1-3`, `temperature`, `esp_vu`, `consigne_ecran`, `mode_fonct`, `nuit`, `thermo_*` |
| `commandes` | Queue: `id, date_demande, type, valeur, statut (attente/envoi/envoyee/echec/ignoree), date_statut` |
| `minuteurs` | `echeance, action, statut` |
| `programmes` | `jours, heure, action, flamme, vent1-3, actif, derniere, mode, consigne` |
| `apprentissage` | Frame and temperature records for studying temperature regulation |
| `journal` | ESP32 log |

**Back up** `poele.db` before editing the database.

## Settings to customize

The “Ouvrir le mode secours” (Open fallback mode) link in `index.html` and `telecommande.html` points to `http://192.168.1.50/`. Replace it with your ESP32’s fixed address, reserved in your router.
