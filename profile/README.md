# Percipio 👁️

> Room awareness system — detects, monitors, notifies.

Percipio is an ESP32-based device that tracks human presence, monitors environmental conditions, and logs room entries via RFID — streaming everything live to a web dashboard and Telegram.

---

## What it does

- **Radar** — detects up to 3 people in the room with X/Y position and speed (LD2450)
- **Environment** — reads temperature, humidity and pressure (BME280)
- **Access log** — identifies who entered the room via RFID card (MFRC522)
- **Gestures** — swipe to navigate the built-in TTGO screen without touching it (APDS-9960)
- **Notifications** — Telegram push on every card scan, `/status` command on demand
- **Dashboard** — live Next.js web UI powered by Supabase real-time subscriptions

---

## Stack

| Layer | Technology |
|---|---|
| Firmware | C++ / Arduino (ESP32) |
| Database | Supabase (PostgreSQL + real-time) |
| Frontend | Next.js + TypeScript |
| Notifications | Telegram Bot API |

---

## Repository structure

```
room-monitor-hq/
├── room-monitor-firmware/   # ESP32 firmware (Arduino)
└── room-monitor-web/        # Next.js dashboard
```

---

## Getting started

### Firmware
1. Copy `config.h.example` → `config.h` and fill in your WiFi credentials and API keys
2. Open `main/main.ino` in Arduino IDE
3. Flash to TTGO T-Display (ESP32)

### Web
```bash
cd room-monitor-web
cp .env.example .env.local   # add Supabase keys
npm install
npm run dev
```

### Database
Run the SQL schema from `room-monitor-firmware/main/schema.sql` in your Supabase project, then enable real-time on all three tables.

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
