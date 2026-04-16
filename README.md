# Automated Wire Cutting System
### ESP32-Based Web-Controlled Cable Cutter
**by Saish Aher**

---

## 📸 Project Gallery

<p align="center">
  <img src="images/setup_view1.jpeg" width="32%" alt="Hardware Setup - View 1"/>
  <img src="images/setup_view2.jpeg" width="32%" alt="Hardware Setup - View 2"/>
  <img src="images/setup_view3.jpeg" width="32%" alt="Hardware Setup - View 3"/>
</p>

---

## 📋 Project Overview

This is an **automated wire/cable cutting machine** built around the **ESP32 microcontroller**. Instead of physical buttons or an LCD, the entire control interface runs in a web browser — the ESP32 creates its own WiFi access point, and you connect to it from any phone, tablet, or laptop to set the length, quantity, and speed, then watch real-time progress.

The machine uses a **stepper motor** (driven by an L298N H-bridge) to feed wire to a precise length, and an **MG996R servo motor** to actuate the cutting blade. Calibration is stored persistently in ESP32 flash so it survives power cycles.

**Key Features:**
- 📱 Browser-based control — no app install needed
- 🔄 Batch cutting with configurable quantity
- ⚡ Adjustable feed speed (1–100%)
- 🛑 Graceful stop + Emergency stop
- 📊 Real-time progress (piece count, steps remaining, %)
- 💾 Persistent calibration via ESP32 Preferences
- 🚫 No ArduinoJson dependency — lightweight custom JSON parser

---

## 🔧 Hardware Components

| Component | Purpose |
|-----------|---------|
| ESP32 Dev Board | Main controller + WiFi AP |
| NEMA 17 Stepper Motor | Wire feed mechanism |
| L298N Motor Driver | 4-wire stepper control |
| MG996R Servo Motor | Cutting blade actuation |
| 12V Power Supply (2–3A) | Motor power |
| 5V Supply / L298N 5V out | ESP32 + servo logic power |

---

## 🔌 Pin Configuration

### L298N → ESP32

| L298N Pin | ESP32 GPIO | Function |
|-----------|-----------|----------|
| IN1 | GPIO 14 | Stepper coil 1A |
| IN2 | GPIO 27 | Stepper coil 1B |
| IN3 | GPIO 26 | Stepper coil 2A |
| IN4 | GPIO 25 | Stepper coil 2B |
| 12V | External 12V | Motor power |
| GND | Common GND | Ground |
| 5V Out | ESP32 VIN (optional) | Power ESP32 |

### MG996R Servo → ESP32

| Servo Wire | ESP32 Pin | Notes |
|------------|-----------|-------|
| Signal (Orange) | GPIO 18 | PWM control |
| VCC (Red) | 5–6V external | Dedicated supply, min 2A |
| GND (Brown) | Common GND | Must share ground |

> ⚠️ **Never power the servo from ESP32 pins** — it draws too much current. Use a dedicated 5V/6V supply.

---

## 🌐 Web Interface

The ESP32 creates a WiFi access point:

| Setting | Value |
|---------|-------|
| SSID | `CableFeeder` |
| Password | None (open) |
| IP Address | `192.168.4.1` |
| Web Port | 80 (HTTP) |

### Controls

- **Length (cm):** 1–2000 cm
- **Quantity:** 1–500 pieces
- **Speed %:** 1–100% of max speed
- **Start** — begin cutting job
- **Stop After Current** — finish current piece then halt
- **Emergency Stop** — immediate halt (requires confirmation)

### Status Display (updates every 300 ms)

```
Job running:    Yes
Current piece:  3
Remaining:      7
Steps to go:    1234
Piece progress: 45%
Cal steps/cm:   66.667
```

---

## ⚙️ Firmware Configuration

```cpp
// Calibration (steps per centimeter)
float STEPS_PER_CM = 200.0f / 3.0f;  // ~66.67

// Speed limits
const float MAX_FEED_SPEED_STEPS_PER_SEC = 800.0f;
const float FEED_ACCEL_STEPS_PER_SEC2   = 400.0f;

// Servo angles
const int CUT_OPEN_ANGLE  = 0;    // blade open
const int CUT_CLOSE_ANGLE = 130;  // blade closed / cutting
const unsigned long CUT_HOLD_MS = 400;  // hold time during cut
```

---

## 🚀 Getting Started

### 1. Hardware Setup
1. Wire L298N to ESP32 per the pin table above
2. Connect servo to GPIO 18 with a dedicated 5V supply
3. Connect 12V to L298N for the stepper
4. Ensure all components share a **common ground**

### 2. Software Setup (PlatformIO)

```ini
; platformio.ini
[env:esp32dev]
platform  = espressif32
board     = esp32dev
framework = arduino

upload_speed  = 921600
monitor_speed = 115200

lib_deps =
    waspinator/AccelStepper@^1.64
    madhephaestus/ESP32Servo@^0.13.0
```

```bash
# Build & upload
pio run --target upload

# Monitor serial output
pio device monitor
```

### 3. Connect & Control
1. Power on the ESP32
2. Connect your device to WiFi: **`CableFeeder`** (no password)
3. Open browser → `http://192.168.4.1`
4. Set length, quantity, speed → click **Start**

---

## 🔧 Calibration

If cut lengths are inaccurate:

1. Cut a test piece and measure the actual length
2. Calculate the correction:
   ```
   new_steps_per_cm = current_steps_per_cm × (requested_cm / actual_cm)
   ```
3. Update `STEPS_PER_CM` in `src/main.cpp` and re-upload

The value is also saved to ESP32 Preferences automatically.

---

## 💻 REST API

The ESP32 exposes three HTTP endpoints:

### `GET /` — Web UI
Returns the HTML control page.

### `GET /status` — System Status
```json
{
  "jobRunning": true,
  "currentPiece": 3,
  "remaining": 7,
  "stepsToGo": 1234,
  "pct": 45.67,
  "stepsPerCm": 66.6667
}
```

### `POST /action` — Send Commands

**Start a job:**
```json
{ "cmd": "start", "cm": 200, "qty": 10, "speed_pct": 50 }
```

**Stop after current piece:**
```json
{ "cmd": "stop" }
```

**Emergency stop:**
```json
{ "cmd": "emergency" }
```

---

## 🐛 Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `CableFeeder` WiFi not visible | ESP32 not booted | Check power; watch Serial Monitor for "AP started" |
| Web page won't load | Wrong URL or not on CableFeeder WiFi | Use `http://` (not https); verify WiFi connection |
| Motor doesn't move | L298N wiring or power | Check GPIO 14/27/26/25 and 12V supply |
| Inaccurate length | Wrong calibration | Recalibrate `STEPS_PER_CM` |
| Servo doesn't cut | GPIO 18 or power issue | Check signal wire and dedicated 5V supply |
| Emergency stop unresponsive | Network drop | Power-cycle ESP32 |

---

## 📊 System Specifications

| Parameter | Value |
|-----------|-------|
| Max feed speed | 800 steps/sec |
| Acceleration | 400 steps/s² |
| Length range | 1–2000 cm |
| Batch size | 1–500 pieces |
| Cut cycle time | ~2–3 seconds |
| Default calibration | 66.67 steps/cm |
| Status poll interval | 300 ms |
| WiFi range | ~30–50 m (open space) |

---

## 🛡️ Safety

- Keep hands away from the cutting area during operation
- Test at low speed (30%) before running full jobs
- Use **Emergency Stop** if anything behaves unexpectedly
- Disconnect power before any maintenance or rewiring
- Ensure the blade guard is in place before starting

---

## 📚 Libraries Used

| Library | Author | Purpose |
|---------|--------|---------|
| [AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/) | Mike McCauley | Smooth stepper control with acceleration |
| [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) | Kevin Harrington & John K. Bennett | Stable PWM servo control on ESP32 |
| WiFi / WebServer | Espressif (built-in) | WiFi AP + HTTP server |
| Preferences | Espressif (built-in) | Persistent calibration storage |

---

## 🔮 Possible Future Enhancements

- WebSocket for real-time updates (replace polling)
- OTA firmware updates
- Password-protected WiFi AP
- Web-based calibration wizard
- MQTT integration for smart-home/IoT dashboards
- Closed-loop feedback with rotary encoder
- Job history logging to SPIFFS

---

## 📁 Documentation

| File | Description |
|------|-------------|
| [`README.md`](README.md) | Project overview (this file) |
| [`Documentation.md`](Documentation.md) | Full technical documentation — architecture, DFDs, results |
| [`WIRING_DIAGRAM.md`](WIRING_DIAGRAM.md) | Complete wiring & circuit connections |
| [`WEB_CONTROL_GUIDE.md`](WEB_CONTROL_GUIDE.md) | Web interface usage guide |
| [`UPLOAD_INSTRUCTIONS.md`](UPLOAD_INSTRUCTIONS.md) | Firmware upload guide (PlatformIO & Arduino IDE) |
| [`QUICKSTART_WEB.md`](QUICKSTART_WEB.md) | Quick start reference card |

---

## 📄 License

This project is provided for educational and personal use.

---

*— Saish Aher*
