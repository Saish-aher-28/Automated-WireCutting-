# Technical Documentation
## Automated Wire Cutting System
### by Saish Aher

---

## Abstract

This project presents the design, implementation, and evaluation of an **Automated Wire Cutting System** — a cyber-physical system engineered to automate the labor-intensive process of cutting electrical wires to precise, user-defined lengths.

The system is built around the **ESP32 microcontroller** (dual-core Tensilica Xtensa LX6, integrated Wi-Fi). Mechanical actuation is achieved through a hybrid mechatronic design: a **NEMA 17 bipolar stepper motor** managed by an **L298N dual H-bridge driver** for high-precision linear wire feed, and an **MG996R digital servo motor** for the cutting action.

A key feature is the entirely **browser-based Human-Machine Interface (HMI)**. By hosting a web server directly on the ESP32, the system eliminates the need for any dedicated control hardware or software installation — any Wi-Fi-enabled device can command and monitor the machine through an intuitive web application.

---

## Table of Contents

1. [Introduction](#chapter-1--introduction)
2. [Literature Review](#chapter-2--literature-review)
3. [Proposed System / Methodology](#chapter-3--proposed-system--methodology)
4. [Design & Implementation](#chapter-4--design--implementation)
5. [Results & Discussion](#chapter-5--results--discussion)
6. [Conclusion & Future Scope](#chapter-6--conclusion--future-scope)
7. [References](#7-references)
8. [Appendix](#8-appendix)

---

## Chapter 1 — Introduction

### 1.1 Industrial Context

The Fourth Industrial Revolution (Industry 4.0) is characterized by the convergence of digital, physical, and biological systems. In manufacturing, this translates to the rise of the "smart factory," where cyber-physical systems and IoT devices enable unprecedented levels of automation and production flexibility.

A fundamental yet often overlooked component of virtually all electronic and electrical systems is the wiring harness. The creation of these harnesses — especially for custom applications, prototypes, and low-volume production runs — remains a significant bottleneck, often reliant on manual labor. This project applies the principles of smart automation to this critical aspect of electrical assembly.

### 1.2 Problem Statement

Manual wire cutting is inherently non-scalable, susceptible to human error, and leads to material wastage from inaccurate cuts. The problem is the absence of a **cost-effective, easily deployable, and precise automated system** for wire cutting that is accessible to smaller enterprises, research labs, and individual innovators who cannot justify the capital expenditure for industrial-scale machinery.

### 1.3 Project Objectives

**Primary Objectives:**
- Design and construct a mechatronic prototype capable of automatically feeding and cutting single-core electrical wire
- Achieve dimensional accuracy with mean error < ±1% and high repeatability for cut lengths ranging from 10 mm to 2000 mm
- Develop and deploy a fully functional browser-based HMI, eliminating the need for dedicated physical controls

**Secondary Objectives:**
- Implement advanced motor control with acceleration/deceleration ramping
- Create a modular and extensible software architecture
- Ensure calibration constants persist between operational sessions

### 1.4 Scope & Delimitations

**Scope:** Complete design lifecycle of a proof-of-concept prototype — mechanical design, electronic circuit design, embedded firmware development, and web front-end development.

**Delimitations:** This is a proof-of-concept, not a commercial product. Functionality is limited to cutting (no stripping, crimping, or tinning). Designed for common copper wires (20–28 AWG). The web server's security model is suitable for a trusted local network.

### 1.5 Performance Metrics

| Metric | Definition |
|--------|-----------|
| Accuracy | % error between target length and mean of measured samples |
| Precision | Standard deviation of measured lengths (lower = better) |
| Throughput | Pieces per minute (PPM) for a standard length |
| Usability | Ease of setup, clarity of web interface, robustness |

---

## Chapter 2 — Literature Review

### 2.1 Industrial-Grade Wire Processing Systems

High-end industrial platforms (e.g., Schleuniger, Komax, Artos Engineering) use:
- **Servo drives** for closed-loop feedback control (accuracy in hundredths of a millimeter)
- **Dedicated PLCs** for real-time automation
- **Sophisticated HMIs** for production management and diagnostics
- **Integrated QA** — camera-based inspection, crimp force monitoring

These systems typically cost **₹40 Lakhs and above**, making them inaccessible for low-volume or prototyping work.

### 2.2 Open-Source Prototyping Efforts

Most community-driven alternatives are built on Arduino platforms with CNC shields. Key limitations:

1. **Sub-optimal UX** — character LCD displays, rotary encoder input
2. **Unsophisticated motion control** — no S-curve profiles, prone to mechanical resonance
3. **Tethered USB dependence** — requires a dedicated host computer, no standalone operation

### 2.3 Stepper vs. Servo Motors

| Aspect | Stepper Motor | Servo Motor |
|--------|--------------|-------------|
| Control | Open-loop | Closed-loop |
| Cost | Lower | Higher |
| Complexity | Simpler | More complex |
| Step loss | Possible under overload | Not possible |

For this project's wire feed mechanism, a **stepper motor** is optimal — the load is constant and predictable, and the required precision is achievable with the AccelStepper library.

### 2.4 Identified Gap

A significant gap exists between expensive industrial equipment and basic DIY projects. This project targets the **"prosumer" segment** — sophisticated hobbyists, SMEs, educational institutions, and small-scale fabrication workshops — by integrating IoT paradigms via the ESP32.

---

## Chapter 3 — Proposed System / Methodology

### 3.1 System Architecture

The system is a distributed architecture where the HMI (client browser) is decoupled from the control unit (ESP32 server). The control philosophy for wire feed is **open-loop digital control**, relying on the inherent precision of the stepper motor.

### 3.2 Component Selection

#### ESP32 Microcontroller
- **Dual-core architecture** — one core handles the network stack, the other handles real-time motor control
- **Integrated Wi-Fi** (802.11 b/g/n) — fundamental to the web-based HMI concept
- **520 KB SRAM** — ample for web server buffers and application code

#### NEMA 17 Stepper Motor (1.8°/step, 200 steps/rev)
- Excellent holding torque — prevents wire slipping backward
- High resolution with microstepping
- Mechanically interchangeable (standard faceplate dimensions)

#### L298N H-Bridge Driver
- Takes 3.3V logic from ESP32 and switches 12V to motor windings
- Includes flyback diodes for motor voltage spike protection
- Cost-effective and robust for this application

#### MG996R Digital Servo Motor
- **Digital servo** — higher frequency PWM processing, faster response, narrower dead band
- **Stall torque >10 kg·cm at 6V** — sufficient to actuate the cutting blade
- Controlled via PWM: 1 ms = 0°, 1.5 ms = 90°, 2 ms = 180°

### 3.3 Hardware & Software Specifications

**Hardware:**
- Controller: ESP32-WROOM-32
- Feed Motor: NEMA 17 Bipolar Stepper, 1.8°/step
- Motor Driver: L298N Dual H-Bridge
- Cutter: MG996R Digital Servo, 10 kg·cm stall torque
- Power: 12V 2A SMPS

**Software:**
- Development: PlatformIO IDE + VS Code
- Framework: Arduino Core for ESP32
- Libraries: AccelStepper, ESP32Servo, WiFi (built-in), WebServer (built-in), Preferences (built-in)

### 3.4 Operational Workflow

1. User enters parameters in HTML form → JavaScript serializes to JSON
2. `fetch()` POST request sent to ESP32 `/action` endpoint
3. ESP32 parses JSON, extracts length and quantity
4. Calibration factor converts length → target step count
5. AccelStepper calculates trapezoidal motion profile (accelerate → cruise → decelerate)
6. L298N energizes stepper coils in sequence → wire feeds
7. On reaching target position → servo actuates cutting blade
8. System decrements remaining count → repeats or completes job
9. `/status` endpoint polled every 300 ms → client updates DOM

---

## Chapter 4 — Design & Implementation

### 4.1 Electronic Subsystem

Power distribution:
- Central 12V SMPS → L298N (motor power)
- L298N 5V output → ESP32 VIN (logic power)
- Dedicated 5V/2A supply → MG996R servo

Decoupling capacitors (100nF ceramic + 10µF electrolytic) placed close to power input pins of ESP32 and L298N to filter high-frequency noise. Common ground plane established for all components.

### 4.2 Firmware Architecture

**`setup()`:**
- Initializes Serial, GPIO pin modes
- Loads calibration from ESP32 Preferences
- Configures AccelStepper (max speed, acceleration)
- Attaches servo, sets to open position
- Starts WiFi soft AP
- Registers HTTP route handlers
- Starts WebServer

**`loop()`:**
- Calls `server.handleClient()` — non-blocking HTTP handling
- Checks `emergencyActive` flag
- If `pieceFeeding`: calls `stepper.run()` (non-blocking AccelStepper step)
- On `distanceToGo() == 0`: calls `performCut()`, decrements count, starts next piece or completes job

**Key Functions:**

| Function | Purpose |
|----------|---------|
| `beginPiece()` | Calculates steps, commands stepper move |
| `performCut()` | Ramps servo to close angle, holds, returns |
| `handleStatus()` | Returns JSON status to client |
| `handleAction()` | Processes start/stop/emergency commands |
| `extractJsonInt()` | Lightweight JSON integer parser (no ArduinoJson) |
| `buildStatusJson()` | Builds JSON response string |

### 4.3 Web HMI

The interface is a Single Page Application (SPA):

- **HTML5** — semantic structure with `<form>`, `<input>`, `<button>` elements
- **CSS** — responsive layout, adapts to phone and desktop screens
- **JavaScript** — `fetch()` API for async POST requests; `setTimeout()` polling every 300 ms for status; DOM manipulation to update status fields

No external frameworks or libraries — the entire UI is embedded in the ESP32 firmware as a PROGMEM string.

---

## Chapter 5 — Results & Discussion

### 5.1 Test Methodology

**Testbed:** Fully assembled prototype, 24 AWG solid-core copper wire, digital caliper (0.01 mm resolution), laptop with Chrome browser.

**Calibration:** `STEPS_PER_CM` determined by feeding 100 mm, measuring actual result, adjusting proportionally.

**Three test sets:**
1. **Static Length Test** — 30 samples each of 20 mm, 150 mm, 750 mm at 70% speed
2. **Variable Speed Test** — 30 samples of 150 mm at 40%, 70%, 100% speed
3. **Throughput Test** — 50 pieces of 100 mm

### 5.2 Results

**Table 1: Accuracy & Precision (Speed = 70%)**

| Target (mm) | n | Mean (mm) | Std Dev (σ) | Mean Error |
|-------------|---|-----------|-------------|------------|
| 20.00 | 30 | 20.08 | 0.09 | +0.40% |
| 150.00 | 30 | 149.81 | 0.23 | −0.13% |
| 750.00 | 30 | 748.95 | 0.41 | −0.14% |

**Table 2: Effect of Speed on Precision (Target = 150 mm)**

| Speed | Mean (mm) | Std Dev (σ) |
|-------|-----------|-------------|
| 40% | 149.96 | 0.18 |
| 70% | 149.81 | 0.23 |
| 100% | 150.22 | 0.52 |

**Throughput:** 50 × 100 mm job completed in 2 min 10 sec → **~23 pieces per minute**

### 5.3 Analysis

- Mean error remained well within ±1% across all tests — primary objective met
- Standard deviation is very low at 40% and 70% speed — excellent repeatability
- At 100% speed, increased variance is due to micro-vibrations and potential momentary wire slippage during rapid acceleration/deceleration

**Error sources:**
- **Systematic:** Miscalibrated `STEPS_PER_CM` — consistent % error, more pronounced at longer lengths
- **Random:** Wire slippage, mechanical backlash, microstepping torque variation
- **Dynamic:** Motor torque drops at high speed → more susceptible to step loss

---

## Chapter 6 — Conclusion & Future Scope

### 6.1 Achievements

This project successfully designed and built a functional, precise, and user-friendly automated wire cutting system. The integration of a dual-core SoC managing both real-time motor control and an asynchronous web server is a significant architectural achievement. Both primary objectives — sub-1% accuracy and a fully browser-based HMI — were met.

### 6.2 Limitations

- **Mechanical robustness** — 3D-printed parts limit long-term durability
- **Open-loop vulnerability** — cannot detect or correct missed steps or wire slippage
- **Material specificity** — optimized for a single wire gauge; different materials require recalibration

### 6.3 Future Enhancements

- **Closed-loop control** — add rotary encoder to directly measure wire movement
- **MQTT / IIoT integration** — publish status to a broker for smart factory dashboards
- **Machine vision QA** — ESP32-CAM to inspect cut quality
- **OTA firmware updates** — update firmware over WiFi
- **WebSocket** — replace HTTP polling for true real-time updates
- **Multi-material profiles** — save calibration settings per wire type

---

## 7. References

- Espressif Systems, "ESP32-WROOM-32 Datasheet," 2023
- AccelStepper Library Documentation — http://www.airspayce.com/mikem/arduino/AccelStepper/
- Horowitz, P., & Hill, W. (2015). *The Art of Electronics* (3rd ed.). Cambridge University Press
- Random Nerd Tutorials — ESP32 Access Point Web Server: https://randomnerdtutorials.com/esp32-access-point-ap-web-server/
- Random Nerd Tutorials — ESP32 Preferences: https://randomnerdtutorials.com/esp32-save-data-permanently-preferences/

---

## 8. Appendix

### A.1 Bill of Materials

| Component | Description | Approx. Cost |
|-----------|-------------|-------------|
| ESP32 Dev Board | Main microcontroller + WiFi | ₹400 |
| NEMA 17 Stepper Motor | Wire feed mechanism | ₹600 |
| L298N Motor Driver | H-bridge stepper control | ₹150 |
| MG996R Servo Motor | Cutting mechanism | ₹250 |
| 12V 2A Power Supply | Motor power | ₹500 |
| Miscellaneous (wires, connectors, frame) | — | ₹300 |
| **Total** | | **~₹2,200** |

### A.2 Key Source Code — Job Start & Main Loop

```cpp
// Job start handler (simplified)
if (cmd == "start") {
    requestedCm    = extractJsonInt(body, "cm", 100);
    requestedQty   = extractJsonInt(body, "qty", 1);
    cyclesRemaining = requestedQty;
    currentPiece   = 1;
    jobRunning     = true;
    emergencyActive = false;
    float speed = (speed_pct / 100.0f) * MAX_FEED_SPEED_STEPS_PER_SEC;
    stepper.setMaxSpeed(speed);
    beginPiece();
}

// Main loop state machine
void loop() {
    server.handleClient();
    if (emergencyActive) { stepper.disableOutputs(); return; }
    if (pieceFeeding) {
        stepper.run();
        if (stepper.distanceToGo() == 0) {
            performCut();
            pieceFeeding = false;
            cyclesRemaining--;
            if (cyclesRemaining > 0) { currentPiece++; beginPiece(); }
            else { jobRunning = false; stepper.disableOutputs(); }
        }
    }
}
```

---

*Document prepared by Saish Aher*
