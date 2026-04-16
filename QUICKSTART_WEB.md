# 🚀 Quick Start — Web-Enabled Wire Cutter
### ESP32 Cable Cutter by Saish Aher

---

## ⚡ Super Quick Start (3 Steps)

### 1️⃣ Upload Code
```powershell
# In VS Code terminal (PlatformIO)
pio run --target upload
```

### 2️⃣ Connect to WiFi
- Look for WiFi network: **`CableFeeder`**
- Connect (no password required)

### 3️⃣ Open Web Interface
- Browser → **`http://192.168.4.1`**
- Start cutting!

---

## 📋 Complete Setup

### Hardware Checklist
- ✅ ESP32 connected to L298N (GPIO 14, 27, 26, 25)
- ✅ Servo connected to GPIO 18
- ✅ 12V power to L298N
- ✅ Common ground between all components
- ✅ USB cable for programming

### Software Requirements
- ✅ PlatformIO installed (or Arduino IDE)
- ✅ Code uploaded to ESP32
- ✅ Serial Monitor shows "AP started"

---

## 🔌 Upload Methods

### Method 1: PlatformIO (Recommended)
```powershell
# Upload firmware
pio run --target upload

# Monitor serial output
pio device monitor
```

### Method 2: Arduino IDE
1. Install ESP32 board support
2. Install libraries:
   - AccelStepper (by Mike McCauley)
   - ESP32Servo (by Kevin Harrington)
3. Tools → Board → **ESP32 Dev Module**
4. Tools → Port → select your COM port
5. Click **Upload**

---

## 🌐 Access Web Interface

### Connect to WiFi Access Point

**On Phone/Tablet:**
1. Settings → WiFi
2. Select **"CableFeeder"**
3. Connect (ignore "no internet" warning — this is normal)

**On Computer:**
1. WiFi icon → Select **"CableFeeder"**
2. Connect

### Open Control Panel
**URL:** `http://192.168.4.1`

Works on:
- ✅ Chrome
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Any mobile browser

---

## 🎮 Using the Interface

### Set Parameters
```
Length (cm):  [___200___]  ← Cable length (1-2000)
Quantity:     [____10____]  ← Number of pieces (1-500)
Speed %:      [____50____]  ← Motor speed (1-100)
```

### Click Start
- Motor begins feeding
- Watch real-time progress
- Automatic cutting after each piece

### Monitor Status
```
Job running:   Yes
Current piece: 3
Remaining:     7
Steps to go:   1234
Piece progress: 45%
Cal steps/cm:  66.667
```

---

## 🔧 First Time Setup

### Test Run
1. Set length: **10 cm**
2. Set quantity: **1**
3. Set speed: **30%** (slow for testing)
4. Click **Start**
5. Watch operation
6. Verify cut length

### Calibration
If cut length is incorrect:

1. Measure actual length
2. Calculate new calibration:
   ```
   new_steps_per_cm = 66.67 × (requested / actual)
   ```
3. Update in code:
   ```cpp
   float STEPS_PER_CM = <your_value>;
   ```
4. Re-upload firmware

**Example:**
- Requested: 10 cm
- Actual: 9.5 cm
- New value: 66.67 × (10 / 9.5) = **70.18**

---

## 🐛 Troubleshooting

### Can't See WiFi Network
```
✅ Check Serial Monitor for "AP started"
✅ ESP32 powered correctly?
✅ Wait 5-10 seconds after power on
✅ Try restarting ESP32
```

### Web Page Won't Load
```
✅ Connected to "CableFeeder"?
✅ Using http:// (not https://)?
✅ Correct IP: 192.168.4.1?
✅ Try clearing browser cache
```

### Motor Not Moving
```
✅ Check Serial Monitor for errors
✅ 12V power connected to L298N?
✅ Motor connections correct?
✅ Try lower speed (30%)
```

### Wrong Length
```
✅ Recalibrate STEPS_PER_CM
✅ Check for cable slippage
✅ Test with slower speed
✅ Verify stepper motor wiring
```

---

## 📱 Mobile Quick Reference

### iOS
1. Settings → Wi-Fi → "CableFeeder"
2. Safari → `192.168.4.1`
3. Add to Home Screen (optional)

### Android
1. Settings → Wi-Fi → "CableFeeder"
2. Chrome → `192.168.4.1`
3. Menu → Add to Home screen (optional)

---

## ⚙️ Serial Monitor Output

**Baud Rate:** 115200

**Expected Output:**
```
Steps per cm = 66.6667
AP started: CableFeeder
AP IP: 192.168.4.1
HTTP server started

[When job starts]
Begin piece 1/10 : 200 cm -> 13333 steps
Piece 1 finished (actual steps 13333)
Cut: ramping servo to close...
Cut done, servo returned to open.
Job complete
```

---

## 📊 Default Values

| Parameter | Default Value |
|-----------|--------------|
| WiFi SSID | CableFeeder |
| WiFi Password | None (open) |
| IP Address | 192.168.4.1 |
| Web Port | 80 |
| Calibration | 66.67 steps/cm |
| Max Speed | 800 steps/sec |
| Servo Open | 0° |
| Servo Close | 130° |

---

## 🚨 Safety

- ⚠️ Keep hands away from cutting area
- ⚠️ Use emergency stop if anything goes wrong
- ⚠️ Monitor first few pieces closely
- ⚠️ Don't power off mid-operation
- ⚠️ Disconnect power before maintenance

---

## 📚 Related Documentation

- [`README.md`](README.md) — Complete project overview
- [`WEB_CONTROL_GUIDE.md`](WEB_CONTROL_GUIDE.md) — Full web interface guide
- [`WIRING_DIAGRAM.md`](WIRING_DIAGRAM.md) — Hardware connections
- [`UPLOAD_INSTRUCTIONS.md`](UPLOAD_INSTRUCTIONS.md) — Upload help
- [`Documentation.md`](Documentation.md) — Full technical documentation

---

**🎉 You're Ready to Cut! 🎉**

*— Saish Aher*
