# Web Control Guide
## ESP32 Wire Cutter — WiFi Access Point Interface
### by Saish Aher

---

## 🌐 Web-Based Control System

This wire cutter uses a **WiFi Access Point** for control — no router needed!

**Key Features:**
- ✅ No external WiFi network required — ESP32 creates its own
- ✅ Control from phone, tablet, or laptop
- ✅ Real-time progress monitoring
- ✅ Batch cutting with quantity support
- ✅ Adjustable speed control
- ✅ Emergency stop with confirmation

---

## 🚀 Quick Start

### Step 1: Power On ESP32
1. Connect 12V power supply to L298N
2. ESP32 will automatically start
3. Wait ~5 seconds for WiFi AP to initialize

### Step 2: Connect to WiFi Access Point

**On your phone/tablet/laptop:**
1. Open WiFi settings
2. Look for network: **`CableFeeder`**
3. Connect (no password required)
4. Wait for connection confirmation

**WiFi Details:**
| Setting | Value |
|---------|-------|
| SSID | `CableFeeder` |
| Password | None (open network) |
| IP Address | `192.168.4.1` |

### Step 3: Open Web Interface
1. Open any web browser
2. Navigate to: **`http://192.168.4.1`**
3. Web interface loads instantly

---

## 🎮 Using the Web Interface

### Web Page Layout

```
┌─────────────────────────────────────┐
│        ESP32 Cable Feeder           │
├─────────────────────────────────────┤
│ Length (cm): [____200____]          │
│ Quantity:    [_____1_____]          │
│ Speed %:     [____50_____]          │
│                                     │
│ [Start] [Stop After Current] [🚨EM] │
├─────────────────────────────────────┤
│ Status Box:                         │
│ Job running: No                     │
│ Current piece: 0                    │
│ Remaining: 0                        │
│ Steps to go: 0                      │
│ Piece progress: 0%                  │
│ Cal steps/cm: 66.667                │
└─────────────────────────────────────┘
```

### Input Parameters

#### 1. Length (cm)
- Range: 1–2000 cm (20 meters)
- Default: 200 cm
- Enter desired wire length

#### 2. Quantity
- Range: 1–500 pieces
- Default: 1 piece
- Number of identical pieces to cut

#### 3. Speed %
- Range: 1–100%
- Default: 50%
- 50% recommended for first use

### Control Buttons

**Start** — Begins cutting operation immediately

**Stop After Current** — Graceful stop: completes current piece, then halts

**Emergency Stop 🚨** — Requires confirmation. Immediate halt, motors disabled. Restart ESP32 to resume.

---

## 📊 Real-Time Status Display

Updates every 300 ms (3× per second):

| Field | Description | Example |
|-------|-------------|---------|
| Job running | Yes/No | Yes |
| Current piece | Piece being cut | 3 |
| Remaining | Pieces left | 7 |
| Steps to go | Steps left for current piece | 1234 |
| Piece progress | Completion % | 45% |
| Cal steps/cm | Calibration value | 66.667 |

---

## 💡 Usage Examples

### Single Piece
1. Length: `100` cm, Quantity: `1`, Speed: `50`%
2. Click **Start** → wait → remove piece

### Batch of 10 Pieces
1. Length: `200` cm, Quantity: `10`, Speed: `60`%
2. Click **Start** → monitor progress (1/10, 2/10…)
3. Collect all pieces when done

### Testing / Calibration
1. Length: `10` cm, Quantity: `1`, Speed: `30`%
2. Click **Start** → measure actual cut length
3. Adjust calibration if needed

---

## 🔧 Troubleshooting

### Cannot See "CableFeeder" WiFi
1. Check Serial Monitor (115200 baud) — look for "AP started: CableFeeder"
2. Restart ESP32
3. Move closer to ESP32 (within 10 metres)

### Web Page Won't Load
1. Verify connected to "CableFeeder" WiFi
2. Use `http://192.168.4.1` (not https)
3. Clear browser cache
4. Try a different browser

### Status Not Updating
1. Refresh page (F5)
2. Check WiFi connection strength
3. Use only one device at a time

### Motor Not Moving After Start
1. Check Serial Monitor for errors
2. Verify L298N 12V power supply
3. Check motor connections
4. Try lower speed (30–40%)

### Cutting Wrong Length
1. Recalibrate `STEPS_PER_CM`
2. Check for wire slippage
3. Test at slower speed
   ```
   new_steps_per_cm = current × (requested / actual)
   ```

---

## 🔐 Security Notes

The network is open by default — suitable for a personal workshop. To add a password, change in `src/main.cpp`:

```cpp
// From:
WiFi.softAP(AP_NAME);

// To:
WiFi.softAP(AP_NAME, "YourPassword123");
```

Then re-upload the firmware.

---

## 📱 Mobile Device Tips

### iOS
1. Settings → Wi-Fi → "CableFeeder"
2. Dismiss "No Internet Connection" (normal)
3. Safari → `http://192.168.4.1`
4. Share → Add to Home Screen for app-like access

### Android
1. Settings → Wi-Fi → "CableFeeder"
2. Tap "Connect anyway"
3. Chrome → `http://192.168.4.1`
4. Menu → Add to Home screen

### Windows / Mac
1. Click WiFi icon → select "CableFeeder"
2. Open browser → `http://192.168.4.1`

---

## 🎯 Best Practices

**Before starting:**
- ✅ Verify wire is loaded properly
- ✅ Check blade is in open position
- ✅ Test with a single piece first
- ✅ Start at 50% speed

**During operation:**
- ✅ Keep browser tab open
- ✅ Stay connected to WiFi
- ✅ Use "Stop After Current" for graceful stop

**After operation:**
- ✅ Let servo return to open position
- ✅ Collect all cut pieces
- ✅ Power off when done

---

## 🌟 Advanced — API Access

Control the system programmatically:

**Get Status:**
```bash
curl http://192.168.4.1/status
```

**Start Job:**
```bash
curl -X POST http://192.168.4.1/action \
  -H "Content-Type: application/json" \
  -d '{"cmd":"start","cm":200,"qty":10,"speed_pct":50}'
```

**Stop:**
```bash
curl -X POST http://192.168.4.1/action \
  -H "Content-Type: application/json" \
  -d '{"cmd":"stop"}'
```

---

## 📚 Related Documentation

- [`README.md`](README.md) — Complete project overview
- [`WIRING_DIAGRAM.md`](WIRING_DIAGRAM.md) — Hardware connections
- [`UPLOAD_INSTRUCTIONS.md`](UPLOAD_INSTRUCTIONS.md) — Firmware upload guide
- [`QUICKSTART_WEB.md`](QUICKSTART_WEB.md) — Quick reference card
- [`Documentation.md`](Documentation.md) — Full technical documentation

---

**📱 Happy Cutting via WiFi! 📱**

*— Saish Aher*
