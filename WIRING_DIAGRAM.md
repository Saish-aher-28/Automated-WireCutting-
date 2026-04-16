# Wiring Diagram & Circuit Connections
## ESP32 Wire Cutter — Web-Based System
### by Saish Aher

---

## 🔌 Power Distribution

```
12V Power Supply
├── L298N Motor Driver (12V input)
│   └── 5V Output → ESP32 VIN (optional)
│
└── 5V Regulator (if not using L298N 5V out)
    ├── ESP32 (5V or 3.3V)
    └── Servo Motor (5-6V)

Ground Common (CRITICAL!)
├── ESP32 GND
├── L298N GND
├── Servo GND
└── 12V Power Supply GND
```

> ⚠️ **All components MUST share a common ground!**

---

## 📋 Component-by-Component Connections

### 1. L298N Motor Driver → ESP32

| L298N Terminal | ESP32 GPIO | Wire Color | Function |
|----------------|-----------|------------|----------|
| IN1 | GPIO 14 | Yellow | Stepper coil 1A |
| IN2 | GPIO 27 | Orange | Stepper coil 1B |
| IN3 | GPIO 26 | Green | Stepper coil 2A |
| IN4 | GPIO 25 | Blue | Stepper coil 2B |
| 12V | 12V Supply + | Red | Motor power input |
| GND | Common Ground | Black | Ground reference |
| 5V Out | ESP32 VIN (optional) | Red | Can power ESP32 |

### Stepper Motor → L298N

| Stepper Wire | L298N Terminal | Coil | Notes |
|--------------|----------------|------|-------|
| Coil A Wire 1 | OUT1 | Coil A+ | Usually Red |
| Coil A Wire 2 | OUT2 | Coil A- | Usually Green |
| Coil B Wire 1 | OUT3 | Coil B+ | Usually Blue |
| Coil B Wire 2 | OUT4 | Coil B- | Usually Black |

**Motor Troubleshooting:**
- Motor doesn't move → Check power supply and connections
- Motor vibrates but doesn't rotate → Swap one coil pair
- Motor rotates opposite direction → Reverse both coils or change direction in code
- Test with multimeter: coil pairs should have continuity (~1–5Ω)

---

### 2. MG996R Servo Motor → ESP32

| Servo Wire | Color | Connect To | Voltage |
|------------|-------|------------|---------|
| Signal | Orange/Yellow | ESP32 GPIO 18 | 3.3V logic |
| VCC | Red | 5–6V dedicated supply | 5–6V, 2A min |
| GND | Brown/Black | Common Ground | 0V |

> ⚠️ **DO NOT power the servo from ESP32 pins** — it draws too much current. Use a dedicated 5V/6V supply (2A minimum).

**Recommended capacitor across servo power:**
```
5V ──┬─── Servo VCC (Red)
     │
    === 1000µF Capacitor (+ side to 5V)
     │
GND ─┴─── Servo GND (Brown)
```

---

### 3. Complete System Summary

This web-based version only needs:
- ESP32
- L298N + Stepper Motor
- MG996R Servo Motor
- 12V Power Supply (motors) + 5V (logic/servo)

**Not required in this design:**
- ❌ LCD Display
- ❌ Rotary Encoder
- ❌ Physical Buttons

All control is via the web interface.

---

## 🔧 ESP32 Pinout Summary

### Digital Output Pins
| GPIO | Function | Component | Signal Type |
|------|----------|-----------|-------------|
| 14 | Stepper IN1 | L298N | Digital Out |
| 27 | Stepper IN2 | L298N | Digital Out |
| 26 | Stepper IN3 | L298N | Digital Out |
| 25 | Stepper IN4 | L298N | Digital Out |
| 18 | Servo Signal | MG996R | PWM (50Hz) |

### Power Pins
| Pin | Function | Voltage |
|-----|----------|---------|
| VIN/5V | Power Input | 5V |
| 3.3V | Logic Power | 3.3V |
| GND | Ground | 0V (common) |

**Total GPIO usage: only 5 pins!**

---

## ⚡ Power Supply Requirements

```
Main 12V Supply (2–3A recommended)
│
├─→ L298N Motor Driver (12V input)
│   ├─→ Stepper Motor (via OUT1–OUT4)
│   └─→ 5V Output (can power ESP32)
│
├─→ 5V Supply (2A minimum)
│   ├─→ ESP32 (500mA max)
│   └─→ MG996R Servo (up to 2A peak)
│
└─→ Common Ground (MUST be connected!)
```

### Power Consumption

| Component | Voltage | Typical | Peak |
|-----------|---------|---------|------|
| ESP32 | 5V | 150–250mA | 500mA |
| Stepper Motor | 12V | 400mA | 1.2A |
| MG996R Servo | 5–6V | 100mA idle | 2A peak |

**Recommended:** 12V 3A supply (36W) for safe headroom.

---

## 🛠️ Step-by-Step Wiring

1. **Prepare workspace** — clear, well-lit area; label all wires

2. **Power distribution first**
   - Connect 12V supply
   - Create common ground bus
   - Test voltages before connecting components

3. **Connect ESP32**
   - Mount on breadboard/PCB
   - Connect 5V and GND
   - Verify power LED illuminates

4. **Wire L298N**
   - Connect IN1–IN4 to GPIOs 14, 27, 26, 25
   - Connect 12V power
   - Connect GND to common ground
   - Ensure enable jumpers are in place

5. **Connect Stepper Motor**
   - Identify coil pairs (measure resistance)
   - Connect to L298N OUT1–OUT4
   - Secure motor to mounting bracket

6. **Wire Servo Motor**
   - Signal wire → GPIO 18
   - Power → dedicated 5V supply (2A min)
   - GND → common ground
   - Mount servo to cutting mechanism frame

7. **Final Checks**
   - Verify all connections with multimeter
   - Check for short circuits
   - Ensure correct polarity
   - Test continuity on all grounds

---

## 🔍 Troubleshooting Checklist

- [ ] All wires securely connected
- [ ] No exposed wire causing shorts
- [ ] Power supply polarity correct
- [ ] Ground connections solid
- [ ] GPIO pins match code (14, 27, 26, 25, 18)
- [ ] Servo has separate power supply
- [ ] Motor coils connected properly

### Quick Component Tests

**Test ESP32:**
```cpp
void setup() {
  Serial.begin(115200);
  Serial.println("ESP32 OK");
}
```

**Test Servo:**
```cpp
cutterServo.attach(18);
cutterServo.write(90);  // Should move to 90°
```

**Test Stepper:**
- Use the web interface: set 10 cm, 1 piece, 30% speed, click Start

---

## 📐 Mechanical Assembly

### Feed Mechanism
```
[NEMA 17 Motor]
       |
  [Drive Wheel] ← rubber coated
       |
  [Wire Path]
       |
[Pressure Wheel] ← spring loaded
```

### Cutting Assembly
```
[MG996R Servo]
      |
 [Linkage Arm]
      |
 [Blade Holder]
      |
 [Cutting Blade]
```

---

## 🎨 Wiring Best Practices

| Category | Recommendation |
|----------|---------------|
| Power wires (12V) | 18–20 AWG |
| Motor connections | 20–22 AWG |
| Signal wires | 22–26 AWG |
| Power color | Red (+), Black (−) |
| Signal color | Yellow/White |
| Connectors | JST for removable, screw terminals for power |

- Use cable ties for wire management
- Separate power and signal wires
- Use heat shrink tubing on solder joints
- Label all connections

---

## 🚨 Safety Warnings

⚠️ **ELECTRICAL**
- Disconnect power before wiring
- Check polarity before powering on
- Use fuses on power supply
- Keep liquids away from electronics

⚠️ **MECHANICAL**
- Cutting blade is sharp — handle carefully
- Use safety guards around cutting area
- Test at low speed first

⚠️ **COMPONENT PROTECTION**
- Don't exceed voltage ratings
- Ensure adequate current capacity
- Add flyback diodes for motors
- Use capacitors for power filtering

---

## 🔗 Additional Resources

- ESP32 Pinout: https://randomnerdtutorials.com/esp32-pinout-reference-gpios/
- L298N Guide: https://lastminuteengineers.com/l298n-dc-stepper-driver-arduino-tutorial/
- AccelStepper Docs: https://www.airspayce.com/mikem/arduino/AccelStepper/
- ESP32Servo Library: https://github.com/madhephaestus/ESP32Servo

---

## 📚 Related Documentation

- [`README.md`](README.md) — Complete project overview
- [`QUICKSTART_WEB.md`](QUICKSTART_WEB.md) — Quick start guide
- [`WEB_CONTROL_GUIDE.md`](WEB_CONTROL_GUIDE.md) — Web interface usage
- [`UPLOAD_INSTRUCTIONS.md`](UPLOAD_INSTRUCTIONS.md) — Firmware upload
- [`Documentation.md`](Documentation.md) — Full technical documentation

---

*— Saish Aher*
