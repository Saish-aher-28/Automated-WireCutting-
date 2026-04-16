# Upload Instructions
## ESP32 Wire Cutter Firmware — by Saish Aher

---

## 📋 Prerequisites

### Hardware
- ✅ ESP32 Development Board
- ✅ USB Cable (data cable, not charge-only)
- ✅ Working USB port on computer

### Software — choose one:
- **Option A:** PlatformIO with VS Code (recommended)
- **Option B:** Arduino IDE (traditional)

---

## 🚀 Method 1: PlatformIO (Recommended)

### Step 1: Install PlatformIO

**Using VS Code:**
1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X`)
3. Search **"PlatformIO"**
4. Click Install on **"PlatformIO IDE"**
5. Reload VS Code

**Using CLI:**
```powershell
pip install platformio
```

### Step 2: Open Project
1. Open VS Code
2. File → Open Folder
3. Select the project folder (where `platformio.ini` is located)
4. PlatformIO will detect the project automatically

### Step 3: Connect ESP32
1. Connect ESP32 to USB port
2. Wait for drivers to install
3. Check Device Manager for COM port (e.g., COM3, COM7)

### Step 4: Upload Firmware

**Using PlatformIO Toolbar:**
1. Click the PlatformIO icon in the sidebar
2. Click **"Upload"** button (→)
3. Wait for compilation and upload

**Using Terminal:**
```powershell
# Upload firmware
pio run --target upload

# Upload and monitor serial
pio run --target upload && pio device monitor
```

**Expected Output:**
```
Linking .pio\build\esp32dev\firmware.elf
Building .pio\build\esp32dev\firmware.bin
Creating esp32 image...
Successfully created esp32 image
Uploading .pio\build\esp32dev\firmware.bin
esptool.py v3.3
...
Hard resetting via RTS pin...
========================= [SUCCESS] Took X.XX seconds =========================
```

---

## 🔨 Method 2: Arduino IDE

### Step 1: Install Arduino IDE
1. Download from: https://www.arduino.cc/en/software
2. Install (accept defaults)
3. Launch Arduino IDE

### Step 2: Add ESP32 Board Support
1. File → Preferences
2. In **"Additional Board Manager URLs"**, add:
   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```
3. Click OK
4. Tools → Board → Boards Manager
5. Search **"ESP32"**
6. Install **"ESP32 by Espressif Systems"**
7. Wait for installation (can take 5–10 minutes)

### Step 3: Install Required Libraries
1. Tools → Manage Libraries (`Ctrl+Shift+I`)
2. Search and install:

   **Library 1: AccelStepper**
   - Search: `AccelStepper`
   - Install: **AccelStepper by Mike McCauley**

   **Library 2: ESP32Servo**
   - Search: `ESP32Servo`
   - Install: **ESP32Servo by Kevin Harrington**

### Step 4: Open Code
1. Copy the contents of `src/main.cpp`
2. File → New sketch in Arduino IDE
3. Paste the contents
4. Save as `wire_cutter.ino`

### Step 5: Configure Board
1. **Select Board:**
   - Tools → Board → ESP32 Arduino → **ESP32 Dev Module**

2. **Select Port:**
   - Tools → Port → select your COM port

3. **Optional Settings (for faster upload):**
   - Tools → Upload Speed → **921600**
   - Tools → Flash Frequency → **80MHz**

### Step 6: Upload
1. Click **Upload** button (→) or press `Ctrl+U`
2. Wait for compilation (first time is slow)
3. Watch for upload progress
4. Wait for **"Done uploading"** message

**Expected Output:**
```
Sketch uses XXXXX bytes (XX%) of program storage space.
Global variables use XXXXX bytes (XX%) of dynamic memory.

esptool.py v3.3
...
Writing at 0x00010000... (100 %)
Wrote XXXXXX bytes at 0x00010000...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...
```

---

## 🔍 Verify Upload Success

### Check Serial Monitor

**PlatformIO:**
```powershell
pio device monitor
```

**Arduino IDE:**
1. Tools → Serial Monitor
2. Set baud rate: **115200**
3. Set line ending: Newline

**Expected Output:**
```
Steps per cm = 66.6667
AP started: CableFeeder
AP IP: 192.168.4.1
HTTP server started
```

✅ **If you see this, upload was successful!**

---

## 🐛 Troubleshooting

### "Port Busy" Error
1. Close Serial Monitor
2. Close other programs using the serial port
3. Unplug and replug USB cable
4. Try upload again

### "Failed to Connect" Error

**Solution 1: Hold BOOT button**
1. Unplug ESP32
2. Hold **BOOT** button on ESP32
3. Plug in USB while holding
4. Start upload
5. Release BOOT when "Connecting..." appears

**Solution 2: Check drivers**
1. Open Device Manager
2. Look for "Silicon Labs" or "CH340" under Ports
3. If missing, install drivers:
   - CP210x: https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers
   - CH340: http://www.wch.cn/downloads/CH341SER_ZIP.html

**Solution 3: Try different USB port**
- Use USB 2.0 port (not USB 3.0)
- Avoid USB hubs

### Compilation Errors

**Missing AccelStepper:**
```
Error: AccelStepper.h: No such file or directory
```
Fix: Install AccelStepper library

**Missing ESP32Servo:**
```
Error: ESP32Servo.h: No such file or directory
```
Fix: Install ESP32Servo library

**WiFi.h not found:**
```
Error: WiFi.h: No such file or directory
```
Fix: Ensure ESP32 board support is installed

---

## ⚙️ platformio.ini Configuration

```ini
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

---

## 📝 Post-Upload Steps

### 1. Test WiFi Access Point
1. Disconnect USB (or leave connected for power)
2. Wait 5 seconds
3. Check WiFi networks on phone/laptop
4. Look for **"CableFeeder"**

### 2. Test Web Interface
1. Connect to "CableFeeder" WiFi
2. Open browser → `http://192.168.4.1`
3. Verify page loads

### 3. Test Motor Control
1. Set Length: 10 cm
2. Set Quantity: 1
3. Set Speed: 30%
4. Click Start
5. Verify motor moves

---

## 🔄 Updating Firmware

1. Edit `src/main.cpp`
2. Save changes
3. Reconnect USB if disconnected
4. Upload again using the same method
5. Serial Monitor will show restart

> **Calibration persists:** `STEPS_PER_CM` is saved in ESP32 Preferences and survives firmware updates.

---

## 💾 Backup Your Calibration

Before uploading new firmware, note your calibration value:

**Check Serial Monitor:**
```
Steps per cm = 66.6667  ← Write this down!
```

Or check the web status page:
```
Cal steps/cm: 66.667
```

---

## 🎯 Quick Reference — PlatformIO Commands

```powershell
# Build only
pio run

# Upload firmware
pio run --target upload

# Monitor serial
pio device monitor

# Upload and monitor
pio run --target upload && pio device monitor

# Clean build
pio run --target clean

# List connected devices
pio device list
```

### Arduino IDE Shortcuts
- **Verify:** `Ctrl+R`
- **Upload:** `Ctrl+U`
- **Serial Monitor:** `Ctrl+Shift+M`

---

## 📚 Related Documentation

- [`README.md`](README.md) — Complete project overview
- [`QUICKSTART_WEB.md`](QUICKSTART_WEB.md) — Fast setup guide
- [`WEB_CONTROL_GUIDE.md`](WEB_CONTROL_GUIDE.md) — Web interface usage
- [`WIRING_DIAGRAM.md`](WIRING_DIAGRAM.md) — Hardware connections
- [`Documentation.md`](Documentation.md) — Full technical documentation

---

**✅ Upload Complete! Connect to WiFi and start cutting! ✅**

*— Saish Aher*
