# Percipio 📡

> Room awareness system — detects, monitors, notifies.

Percipio is an ESP32-based device that tracks human presence, monitors environmental conditions, and logs room entries via RFID — streaming everything live to a web dashboard and Telegram.

---

## What it does

- **Radar** — detects up to 3 people in the room with X/Y position and speed (LD2450)
- **Environment** — reads temperature, humidity and pressure (BME280)
- **Access log** — identifies who entered the room via RFID card (MFRC522)
- **Gestures** — swipe to navigate the built-in TTGO screen without touching it (APDS-9960)
- **LED feedback** — green on known card, red blinking on unknown, blue for WiFi status
- **Notifications** — Telegram push on every card scan, `/status` command on demand
- **Dashboard** — live Next.js web UI powered by Firebase Firestore real-time listeners

---

## Stack

| Layer | Technology |
|---|---|
| Firmware | C++ / Arduino (ESP32, TTGO T-Display) |
| Database | Firebase Firestore (real-time listeners) |
| Frontend | Next.js + TypeScript |
| Notifications | Telegram Bot API |

---

## Repository structure

```
percipio-hq/
├── percipio-firmware/   # ESP32 firmware (Arduino)
└── percipio-web/        # Next.js dashboard
```

---

## Getting started

### Firmware
1. Copy `main/config.h.example` → `main/config.h` and fill in WiFi credentials and API keys
2. Open `main/main.ino` in Arduino IDE
3. Select board: **NodeMCU-32s** under ESP32 Arduino
4. Flash to TTGO T-Display

### Web
```bash
cd percipio-web
cp .env.local.example .env.local   # add Firebase keys
npm install
npm run dev
```

### Firebase
Create three Firestore collections: `sensor_readings`, `radar_targets`, `rfid_events`.
Real-time is built-in via `onSnapshot()` — no extra setup needed.

---

## Hardware

| Component | Role |
|---|---|
| TTGO T-Display | ESP32 brain + 240×135px screen |
| LD2450 | 24GHz radar — position + speed |
| BME280 | Temperature, humidity, pressure |
| MFRC522 | RFID card reader |
| APDS-9960 | Gesture sensor |
| LED (R/G/B) | Visual status feedback |

---

## Authors

**Mike** · **Jacek**  
Academic project · 2026
