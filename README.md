# Saab93miuPCemu — 2003–2006 Saab 9-3 (9440) MIU Standalone Bench & Sim-Rig Controller Guide

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=KK8LANY5RT7ZC&no_recurring=0&item_name=to+support+more+3AM+projects&currency_code=USD)

Open-source hardware and firmware guide for powering, waking, and driving **every gauge, turn indicator, warning lamp, Night Panel mode, and backlight** on a **2003–2006 Saab 9-3 (9440) Main Instrument Unit (MIU)** from a PC using an **ESP32-S3** and a Single-Wire CAN (`SWCAN`) transceiver. Designed for driving simulators (SimHub, BeamNG.drive, Assetto Corsa, ETS2/ATS), bench diagnostics, and custom cluster swaps.

> [!CAUTION]
> **Safety & Hardware Note:** This software and wiring guide are provided "as is" without warranty of any kind; use at your own risk. Always fuse your `+12V` bench supply (`1A`–`2A`), use a common star ground, and divide the SWCAN transceiver's `5V` `RXD` output down to `3.3V` before connecting to ESP32-S3 GPIO pins.

---

## Table of Contents

- [1. System Architecture](#1-system-architecture)
- [2. Bench Hardware & Wiring](#2-bench-hardware--wiring)
  - [2.1 Required Components](#21-required-components)
  - [2.2 ESP32-S3 ↔ TH8056 SWCAN Pinout](#22-esp32-s3--th8056-swcan-pinout)
  - [2.3 MIU Connector & Power-Up Homing](#23-miu-connector--power-up-homing)
- [3. Waking Up & Keeping the MIU Alive](#3-waking-up--keeping-the-miu-alive)
- [4. Complete I-Bus Control Matrix](#4-complete-i-bus-control-matrix)
  - [4.1 Stepper Gauges (Needles)](#41-stepper-gauges-needles)
  - [4.2 Turn Signals, Exterior Lights & Backlighting](#42-turn-signals-exterior-lights--backlighting)
  - [4.3 Warning Lamps, Telltales & LCD Gear Display](#43-warning-lamps-telltales--lcd-gear-display)
- [5. Direct Gauge & Lamp Override via GMLAN (`0x246` → `0x646`)](#5-direct-gauge--lamp-override-via-gmlan-0x246--0x646)
- [6. ESP32-S3 Sim-Rig Firmware (`miu_sim_controller.ino`)](#6-esp32-s3-sim-rig-firmware-miu_sim_controllerino)
- [7. PC Driving Simulator Integration (SimHub & Python)](#7-pc-driving-simulator-integration-simhub--python)
- [8. Saab 9-3 (9440) Open-Source Ecosystem](#8-saab-9-3-9440-open-source-ecosystem)
- [9. Support, Legal Notice & Disclaimer](#9-support-legal-notice--disclaimer)

---

## 1. System Architecture

```text
[ PC Sim (SimHub / Python) ] --(USB Serial 115200)--> [ ESP32-S3 (TWAI) ] --(33.333 kbps SWCAN)--> [ Saab 9-3 MIU ]
```

- **Single Bus Required (`I-Bus` Only):** The factory MIU (`SW Rev. 12763132 AA`) has **no** P-Bus connection. Every gauge needle, telltale LED, LCD segment, Night Panel dimmer, and diagnostic test runs over **`33.333 kbps` Single-Wire CAN (`GMLAN SWCAN`)**, matching the ESP32-S3's internal `TWAI` controller (`brp = 120`, `tseg_1 = 15`, `tseg_2 = 4`).
- **Self-Contained Microstepping:** The MIU's internal Freescale `MC9S12DG128` handles all stepper damping and sine-table microstepping automatically.

---

## 2. Bench Hardware & Wiring

### 2.1 Required Components

- **2003–2006 Saab 9-3 MIU** (Instrument Cluster, Ref `540`)
- **ESP32-S3** development board
- **SWCAN Transceiver:** `TH8056` (8-pin SOIC), `TH8056KDC` (14-pin SOIC), or `TLE6255G`
- **12V–13.8V DC Power Supply** (`2A` minimum) + **`1A`–`2A` inline fuse**
- **Resistors:** `1 kΩ` + `2 kΩ` (`5V → 3.3V` voltage divider on `RXD`, if using a `5V` logic transceiver) and a **`9.1 kΩ` bus load resistor** (required on a standalone bench harness)

### 2.2 ESP32-S3 ↔ TH8056 SWCAN Pinout

| Signal | ESP32-S3 Pin | 8-Pin `TH8056` | 14-Pin `TH8056KDC` | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **CAN TX** | `GPIO 4` | Pin 1 (`TXD`) | Pin 2 (`TXD`) | `3.3V` logic output |
| **MODE 0** | `GPIO 6` | Pin 2 (`MODE0`) | Pin 3 (`MODE0`) | `HIGH` = Normal, `LOW` = HVWU (`12V` wake) |
| **MODE 1** | `GPIO 7` | Pin 3 (`MODE1`) | Pin 4 (`MODE1`) | `HIGH` = Normal/HVWU, `LOW` = Sleep |
| **CAN RX** | `GPIO 5` | Pin 4 (`RXD`) | Pin 5 (`RXD`) | Divide `5V → 3.3V`: `1 kΩ` series to `GPIO 5`, `2 kΩ` from `GPIO 5` to `GND` |
| **+12V (`VBAT`)** | — | Pin 5 (`VBAT`) | Pin 10 (`VBAT`) | Fused `+12V` (powers `12V` HVWU wake-up pulse) |
| **Bus Load** | — | Pin 6 (`LOAD`) | Pin 11 (`LOAD`) | Connect **`9.1 kΩ` resistor to `GND`** on bench |
| **I-Bus (`SWCAN`)** | — | Pin 7 (`CANH`) | Pin 12 (`CANH`) | Connects to MIU I-Bus pin (`Pin 8` / `Pin 7`) |
| **Ground** | `GND` | Pin 8 (`GND`) | Pins 1, 7, 8, 14 | Common star ground with `12V` PSU and MIU `GND` |

### 2.3 MIU Connector & Power-Up Homing

Verify exact pin numbers against your model-year vehicle wiring schematic before energizing:
- **Battery `+30`:** Fused `+12V`
- **Ground (`GND`):** Common bench `GND`
- **I-Bus (`SWCAN`):** `TH8056` `CANH` (`MIU Pin 8` / `Pin 7`)

> [!NOTE]
> **Normal Power-Up Needle Chatter:** When `+12V` is first applied, the MIU drives all stepper needles against their `0%` mechanical end-stops for `~0.5 s` to home them. This brief chatter is normal factory behavior.

---

## 3. Waking Up & Keeping the MIU Alive

Applying `+12V` alone leaves the MIU asleep. Run this 3-part wake & keep-alive lifecycle:

1. **High-Voltage Wake-Up (`HVWU`):**
   - Set `MODE0 = LOW`, `MODE1 = HIGH` (`12V` HVWU mode).
   - Transmit an empty CAN frame on **`0x100`** (`DLC = 0`).
   - Wait `25 ms`, then switch back to Normal mode (`MODE0 = HIGH`, `MODE1 = HIGH`).
2. **Master Ignition & Battery State (`0x060`, `DLC = 3`, every `500 ms`):**
   - `00 60 8A` = **Ignition ON** (`0x8A` ≈ `13.8V`)
   - `00 A0 8A` = **Engine Running**
   - `00 00 8A` = **Ignition OFF** (allows cluster to enter sleep)
3. **Virtual Network Management (`0x621`, `DLC = 8`, every `3000 ms`):**
   - Initial wake frame: `01 FF 00 00 00 00 00 00`
   - Periodic keep-alive: `00 FF 00 00 00 00 00 00`
   - **Sleep:** Set `0x060` to `00 00 8A` and halt `0x621` TX; the MIU powers down after `~8 seconds`.

---

## 4. Complete I-Bus Control Matrix

### 4.1 Stepper Gauges (Needles)

| Gauge | CAN ID | DLC | Period | Byte / Bit Formula & Example |
| :--- | :--- | :---: | :---: | :--- |
| **Tachometer (`RPM`)** | **`0x108`** | 6 | `50–100 ms` | `b0 & 0x01 = 1` (engine running); `b1:b2` = 16-bit BE `RPM` (`3500 RPM` → `0x0DAC`) |
| **Speedometer (`km/h`)** | **`0x108`** | 6 | `50–100 ms` | `b3:b4` = 16-bit BE `km/h × 10` (`100.0 km/h` → `1000` = `0x03E8`) |
| **Turbo / Boost** *(2.0T/Aero)* | **`0x108`** / **`0x180`** | 6 / 5 | `100 ms` | Scaled manifold pressure byte (`0x00` = vacuum, `0x80` = `0 bar`, `0xFF` = full boost) |
| **Coolant Temperature** | **`0x170`** | 3 | `500 ms` | `b1 = temp_C + 40` (`90 °C` → `130` = `0x82`; `120 °C` → `0xA0` red zone) |
| **Fuel Level** | **`0x535`** | 3 | `1000 ms` | `b0 = 0x20`; `b1` = fuel level (`0x00` = empty + low-fuel lamp, `0x80` = half, `0xFF` = full) |

### 4.2 Turn Signals, Exterior Lights & Backlighting

| Function | CAN ID | DLC | Period | Exact Bytes / Bits |
| :--- | :--- | :---: | :---: | :--- |
| **Turn-Signal Arrows** | **`0x211`** | 4 | `330 ms` | `b2 = 0xA8` (**Left**), `0x54` (**Right**), `0xFC` (**Hazards**), `0x00` (**Off**); `b3 = 0x43` |
| **Turn Stalk State** | **`0x290`** | 5 | `200 ms` | `b4 & 0x40` = Left stalk, `b4 & 0x80` = Right stalk |
| **Backlight Gate & Fogs** | **`0x370`** | 3 | `500 ms` | `b1 & 0x80` = **Lights ON** (enables gauge illumination); `b1 & 0x04` = Front Fog; `b1 & 0x02` = Rear Fog |
| **High-Beam Telltale** | **`0x300`** | 2 | `500 ms` | `b1 = 0x10` (Low Beam), `b1 = 0x20` (**High Beam ON**), `0x00` (Off) |
| **Dimmer & Night Panel** | **`0x460`** | 5 | `1000 ms` | `b0 = 0x40` (**Night Panel ON**) / `0x00` (OFF); `b1` = Cluster PWM (`0x00`–`0xFF`); `b4` = LCD PWM |

### 4.3 Warning Lamps, Telltales & LCD Gear Display

| Indicator / Telltale | CAN ID | DLC | Period | Trigger Bit(s) |
| :--- | :--- | :---: | :---: | :--- |
| **Brake / Handbrake** | **`0x380`** | 6 | `500 ms` | `b0 & 0x20` = Brake warning lamp ON |
| **ABS / EBD Warning** | **`0x091`** | 4 | `500 ms` | `b0 & 0x0C` / `b1 & 0x13` = ABS/EBD fault lamps |
| **ESP / TCS Indicator** | **`0x210`** | 8 | `500 ms` | `b0[6:5]` (`0x20` / `0x40`) = ESP/TCS OFF or active triangle |
| **Check Engine (`MIL` / `CEL`)** | **`0x108`** | 6 | `100 ms` | `b5 & 0x01` = Check Engine lamp ON |
| **Oil / Coolant Alert** | **`0x108`** + **`0x170`** | 6 / 3 | `100 ms` | `0x108` `b0[2:1]` + `0x170` `b0[1:0]` warning flags |
| **Battery / Alternator** | **`0x140`** | 5 | `500 ms` | Charging fault bit while `0x108` engine running is active |
| **Airbag / SRS** | **`0x070`** | 2 | `500 ms` | `b0 & 0xA0` = SRS airbag fault telltale |
| **Door / Trunk Ajar** | **`0x490`** | 2 | `500 ms` | `b0` / `b1` door & trunk ajar bits |
| **Auto Gear (`P/R/N/D/M`)** | **`0x230`** | 1 | `500 ms` | `b0[6:4]` = gear display index (`0`–`7`) |

---

## 5. Direct Gauge & Lamp Override via GMLAN (`0x246` → `0x646`)

At `12763132 AA` memory location `0x4C93`, the MIU's physical GMLAN diagnostic address is **`0x246`** (USDT response on **`0x646`**, UUDT on **`0x546`**):

1. Send `02 10 03 00 00 00 00 00` (`InitiateDiagnosticOperation`) to `0x246` → expects `01 50 ...` on `0x646`.
2. Send `01 3E 00 00 00 00 00 00` (`TesterPresent`) to physical `0x246` (or `FE 01 3E 00 00 00 00 00` to functional `0x101`) every `1.5 s`.
3. Send `0xAE <CPID> <Mask/Data...>` to `0x246` to directly test individual needles or lamps, then send `01 20 00 00 00 00 00 00` (`ReturnToNormalMode`) to resume normal I-Bus control.

---

## 6. ESP32-S3 Sim-Rig Firmware (`miu_sim_controller.ino`)

Accepts newline-terminated ASCII commands over USB Serial (`115200` baud):
- **`G,<rpm>,<kmh>,<coolant_c>,<fuel_pct>,<boost_pct>`** — Update gauges
- **`L,<left>,<right>,<highbeam>,<fog>,<nightpanel>,<brightness>`** — Update indicators & Night Panel
- **`W,<cel>,<abs>,<esp>,<brake>`** — Update warning telltales
- **`SWEEP`** / **`WAKE`** / **`SLEEP`** — Run `0% → 100% → 0%` needle sweep, wake cluster, or enter sleep

```cpp
#include <Arduino.h>
#include "driver/twai.h"

static constexpr gpio_num_t PIN_CAN_TX  = GPIO_NUM_4;
static constexpr gpio_num_t PIN_CAN_RX  = GPIO_NUM_5;
static constexpr int        PIN_IBUS_M0 = 6;
static constexpr int        PIN_IBUS_M1 = 7;

struct SimState {
    bool     awake      = true;
    uint16_t rpm        = 850;
    uint16_t kmh10      = 0;
    int16_t  coolantC   = 90;
    uint8_t  fuelPct    = 75;
    uint8_t  boostPct   = 50;

    bool     turnLeft   = false;
    bool     turnRight  = false;
    bool     highBeam   = false;
    bool     fogLights  = false;
    bool     nightPanel = false;
    uint8_t  brightness = 255;

    bool     warnCel    = false;
    bool     warnAbs    = false;
    bool     warnEsp    = false;
    bool     warnBrake  = false;
} sim;

void setSwcanMode(uint8_t mode) {
    // 0 = Sleep, 1 = Normal, 2 = HVWU (12V wake)
    digitalWrite(PIN_IBUS_M0, (mode == 1) ? HIGH : LOW);
    digitalWrite(PIN_IBUS_M1, (mode == 0) ? LOW  : HIGH);
}

bool sendFrame(uint32_t id, uint8_t dlc, const uint8_t *data) {
    twai_message_t msg = {};
    msg.identifier = id;
    msg.data_length_code = dlc;
    if (dlc > 0 && data) memcpy(msg.data, data, dlc);
    return twai_transmit(&msg, pdMS_TO_TICKS(20)) == ESP_OK;
}

void wakeMiuBus() {
    setSwcanMode(2);
    delay(10);
    sendFrame(0x100, 0, nullptr);
    delay(25);
    setSwcanMode(1);
    delay(20);

    uint8_t vnmfInit[8] = { 0x01, 0xFF, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };
    sendFrame(0x621, 8, vnmfInit);
    sim.awake = true;
}

bool initSwcan33k() {
    twai_general_config_t g_cfg = TWAI_GENERAL_CONFIG_DEFAULT(PIN_CAN_TX, PIN_CAN_RX, TWAI_MODE_NORMAL);
    twai_timing_config_t  t_cfg = {
        .brp = 120, .tseg_1 = 15, .tseg_2 = 4, .sjw = 3, .triple_sampling = false
    };
    twai_filter_config_t f_cfg = TWAI_FILTER_CONFIG_ACCEPT_ALL();
    if (twai_driver_install(&g_cfg, &t_cfg, &f_cfg) != ESP_OK) return false;
    return twai_start() == ESP_OK;
}

void sendFastTelemetry() {
    uint8_t f108[6] = {
        0x01,
        (uint8_t)(sim.rpm >> 8),   (uint8_t)(sim.rpm & 0xFF),
        (uint8_t)(sim.kmh10 >> 8), (uint8_t)(sim.kmh10 & 0xFF),
        (uint8_t)(sim.warnCel ? 0x01 : 0x00)
    };
    sendFrame(0x108, 6, f108);
}

void runNeedleSweep() {
    for (int p = 0; p <= 100; p += 5) {
        sim.rpm = p * 70; sim.kmh10 = p * 26; sim.coolantC = 40 + (p * 80 / 100); sim.fuelPct = p;
        sendFastTelemetry();
        delay(25);
    }
    delay(250);
    for (int p = 100; p >= 0; p -= 5) {
        sim.rpm = p * 70; sim.kmh10 = p * 26; sim.coolantC = 40 + (p * 80 / 100); sim.fuelPct = p;
        sendFastTelemetry();
        delay(25);
    }
    sim.rpm = 850; sim.kmh10 = 0; sim.coolantC = 90; sim.fuelPct = 75;
}

void parseSerialLine(String line) {
    line.trim();
    if (line.equalsIgnoreCase("WAKE"))  { wakeMiuBus(); return; }
    if (line.equalsIgnoreCase("SWEEP")) { runNeedleSweep(); return; }
    if (line.equalsIgnoreCase("SLEEP")) {
        sim.awake = false;
        uint8_t ignOff[3] = { 0x00, 0x00, 0x8A };
        sendFrame(0x060, 3, ignOff);
        return;
    }

    if (line.startsWith("G,")) {
        int r, k, c, f, b;
        if (sscanf(line.c_str(), "G,%d,%d,%d,%d,%d", &r, &k, &c, &f, &b) == 5) {
            sim.rpm      = constrain(r, 0, 8000);
            sim.kmh10    = constrain(k * 10, 0, 2600);
            sim.coolantC = constrain(c, -40, 140);
            sim.fuelPct  = constrain(f, 0, 100);
            sim.boostPct = constrain(b, 0, 100);
        }
    } else if (line.startsWith("L,")) {
        int l, r, hb, fg, np, br;
        if (sscanf(line.c_str(), "L,%d,%d,%d,%d,%d,%d", &l, &r, &hb, &fg, &np, &br) == 6) {
            sim.turnLeft   = l != 0;
            sim.turnRight  = r != 0;
            sim.highBeam   = hb != 0;
            sim.fogLights  = fg != 0;
            sim.nightPanel = np != 0;
            sim.brightness = constrain(br, 0, 255);
        }
    } else if (line.startsWith("W,")) {
        int cel, absW, esp, brk;
        if (sscanf(line.c_str(), "W,%d,%d,%d,%d", &cel, &absW, &esp, &brk) == 4) {
            sim.warnCel   = cel != 0;
            sim.warnAbs   = absW != 0;
            sim.warnEsp   = esp != 0;
            sim.warnBrake = brk != 0;
        }
    }
}

void setup() {
    Serial.begin(115200);
    pinMode(PIN_IBUS_M0, OUTPUT);
    pinMode(PIN_IBUS_M1, OUTPUT);
    setSwcanMode(1);

    delay(500);
    if (!initSwcan33k()) {
        Serial.println("[MIU] ERROR: TWAI init failed");
        while (true) delay(1000);
    }
    wakeMiuBus();
    Serial.println("[MIU] Sim Controller Ready (G/L/W/SWEEP/SLEEP/WAKE)");
}

void loop() {
    static uint32_t t100 = 0, t330 = 0, t500 = 0, t1000 = 0, t3000 = 0;
    static bool blinkPhase = false;
    uint32_t now = millis();

    if (Serial.available()) {
        parseSerialLine(Serial.readStringUntil('\n'));
    }
    if (!sim.awake) return;

    if (now - t100 >= 100) {
        t100 = now;
        sendFastTelemetry();
    }

    if (now - t330 >= 330) {
        t330 = now;
        blinkPhase = !blinkPhase;
        uint8_t b2 = 0x00;
        if (blinkPhase) {
            if (sim.turnLeft && sim.turnRight) b2 = 0xFC;
            else if (sim.turnLeft)             b2 = 0xA8;
            else if (sim.turnRight)            b2 = 0x54;
        }
        uint8_t f211[4] = { 0x00, 0x00, b2, 0x43 };
        sendFrame(0x211, 4, f211);

        uint8_t stalk = (sim.turnLeft ? 0x40 : 0x00) | (sim.turnRight ? 0x80 : 0x00);
        uint8_t f290[5] = { 0x00, 0x00, 0x00, 0x00, stalk };
        sendFrame(0x290, 5, f290);
    }

    if (now - t500 >= 500) {
        t500 = now;
        uint8_t f060[3] = { 0x00, 0xA0, 0x8A };
        sendFrame(0x060, 3, f060);

        uint8_t f170[3] = { 0x00, (uint8_t)(sim.coolantC + 40), 0x00 };
        sendFrame(0x170, 3, f170);

        uint8_t f300[2] = { 0x02, (uint8_t)(sim.highBeam ? 0x20 : 0x10) };
        sendFrame(0x300, 2, f300);

        uint8_t f370[3] = { 0x00, (uint8_t)(0x80 | (sim.fogLights ? 0x06 : 0x00)), 0x00 };
        sendFrame(0x370, 3, f370);

        uint8_t f380[6] = { (uint8_t)(sim.warnBrake ? 0x20 : 0x00), 0, 0, 0, 0, 0 };
        sendFrame(0x380, 6, f380);

        uint8_t f091[4] = { (uint8_t)(sim.warnAbs ? 0x04 : 0x00), 0, 0, 0 };
        sendFrame(0x091, 4, f091);

        uint8_t f210[8] = { (uint8_t)(sim.warnEsp ? 0x20 : 0x00), 0, 0, 0, 0, 0, 0, 0 };
        sendFrame(0x210, 8, f210);
    }

    if (now - t1000 >= 1000) {
        t1000 = now;
        uint8_t f535[3] = { 0x20, (uint8_t)((sim.fuelPct * 255) / 100), 0x00 };
        sendFrame(0x535, 3, f535);

        uint8_t f460[5] = {
            (uint8_t)(sim.nightPanel ? 0x40 : 0x00),
            sim.brightness, sim.brightness, 0x03, sim.brightness
        };
        sendFrame(0x460, 5, f460);
    }

    if (now - t3000 >= 3000) {
        t3000 = now;
        uint8_t vnmf[8] = { 0x00, 0xFF, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };
        sendFrame(0x621, 8, vnmf);
    }
}
```

---

## 7. PC Driving Simulator Integration (SimHub & Python)

### Option A: SimHub (Custom Serial Device)

1. Open **SimHub → Arduino → Custom Serial Devices → Add new serial device**.
2. Select your ESP32-S3 COM port at **`115200` baud** and configure two **Update Messages** (`20 Hz`):
   - **Gauges:**
     ```text
     'G,' + round([Rpms],0) + ',' + round([SpeedKmh],0) + ',' + round([WaterTemperature],0) + ',' + round([FuelPercent],0) + ',50\n'
     ```
   - **Indicators & Lighting:**
     ```text
     'L,' + [TurnIndicatorLeft] + ',' + [TurnIndicatorRight] + ',' + [DataCorePlugin.GameRawData.TruckValues.CurrentValues.LightsValues.BeamHigh] + ',0,0,255\n'
     ```

### Option B: Python Bench Verification Script (`sim_test.py`)

```python
import time
import serial

PORT = "COM5"  # Replace with your ESP32-S3 COM port

with serial.Serial(PORT, 115200, timeout=1) as ser:
    time.sleep(2.0)
    ser.write(b"SWEEP\n")
    time.sleep(2.5)

    # 3500 RPM, 120 km/h, 90 C coolant, 60% fuel, Left blinker + High beam + CEL/ESP ON
    ser.write(b"G,3500,120,90,60,75\n")
    ser.write(b"L,1,0,1,0,0,255\n")
    ser.write(b"W,1,0,1,0\n")
    time.sleep(4.0)

    # Toggle Night Panel ON, blinkers OFF
    ser.write(b"L,0,0,0,0,1,128\n")
    time.sleep(3.0)

    # Return to idle
    ser.write(b"G,850,0,90,60,50\n")
    ser.write(b"L,0,0,0,0,0,255\n")
    ser.write(b"W,0,0,0,0\n")
```

---

## 8. Saab 9-3 (9440) Open-Source Ecosystem

This specification is part of the **openLAN93ng** clean-room vehicle network documentation suite:

| Repository | Target Module / Tool | Bus(es) | Focus |
| :--- | :--- | :---: | :--- |
| **[`openLAN93ng`](https://github.com/jbsanderson92/openLAN93ng)** | **Master Vehicle Network & DIY Guide** | P + I + O + HPD | Topology, complete CAN ID directory & clean-room analysis / memory-map guide |
| **[`openICM2`](https://github.com/jbsanderson92/openICM2)** | Infotainment Control Module 2 (`12782531 AA`) | P + I + O + HPD | Dual-bus gateway, `SID-HPD` UART protocol & Virtual O-Bus emulation |
| **[`openCIM`](https://github.com/jbsanderson92/openCIM)** | Column Integration Module (`12842079 AA`) | P + I | P↔I gateway, `SAS` (`0x130`), stalks (`0x290`/`0x2B0`/`0x2F0`) & ignition (`0x060`) |
| **[`openECU`](https://github.com/jbsanderson92/openECU)** | Trionic 8 ECM (`55569581`) | P-Bus | Dual-`MC68332` architecture, powertrain telemetry & GMLAN diagnostics |
| **[`openTCM`](https://github.com/jbsanderson92/openTCM)** | Aisin `AW55-50SN` TCM (`55560822 AA`) | P-Bus | `SH7055` CAN tables, Sentronic `+/-` shifting & manual-swap emulation |
| **[`openBCM`](https://github.com/jbsanderson92/openBCM)** | Body Control Module (`12779988 AA`) | I-Bus | Exterior lights (`0x300`), blink master (`0x211`), chimes (`0x490`) & RTC (`0x520`) |
| **[`openMIU`](https://github.com/jbsanderson92/openMIU)** | Main Instrument Unit (`12763132 AA`) | I-Bus | Cluster gauges, odometer (`0x450`), telltales & `openmiu.h` reference |
| **[`openUEC`](https://github.com/jbsanderson92/openEUC)** | Underhood Electrical Center (`12783250 BE`) | I-Bus | Front lights (`0x370`), 4-stage `78K0` output pipeline & underhood relays |
| **[`openREC`](https://github.com/jbsanderson92/openREC)** | Rear Electrical Center (`12772126 AE`) | I-Bus | Rear lamps/brake (`0x380`), `PROFET` PWM banks & `0xAE` CPID bitmaps |
| **[`openACC`](https://github.com/jbsanderson92/openACC)** | Automatic Climate Control (`12758248 CA`) | I-Bus | Climate requests (`0x400`) & 63-entry `0xAE` CPID table |
| **[`openDDM`](https://github.com/jbsanderson92/openDDM)** | Driver Door Module (`12772005 BA`) | I-Bus | Master door switches (`0x320`), LHD/RHD adaptation & `CPID 0x01` window control |
| **[`openPDM`](https://github.com/jbsanderson92/openPDM)** | Passenger Door Module (`12772004 BA`) | I-Bus | Passenger door (`0x330`), curb-tilt mirror & `CPID 0x01` window control |
| **[`Saab93miuPCemu`](https://github.com/jbsanderson92/Saab93miuPCemu)** | Standalone MIU Sim-Rig Controller | I-Bus | *(This repository)* `ESP32-S3` + `TH8056` `SWCAN` bench wiring, Arduino `TWAI` & SimHub/Python |

---

## 9. Support, Legal Notice & Disclaimer

If you find this project useful and want to fuel more 3AM clean-room builds, consider donating via PayPal:

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=KK8LANY5RT7ZC&no_recurring=0&item_name=to+support+more+3AM+projects&currency_code=USD)

### Legal Notice & Trademark Disclaimer
- **Independent Clean-Room Interoperability Specification:** Created solely for vehicle diagnostics, repair, education, bench testing, and aftermarket hardware interoperability (consistent with lawful interoperability analysis principles such as 17 U.S.C. § 1201(f) and right-to-repair).
- **No OEM Assets Distributed:** No OEM firmware images, calibration archives, copyrighted code, or proprietary diagnostic software tools are hosted, distributed, or linked in this repository.
- **Security Exclusion:** Anti-theft, vehicle security, key-authentication, and access-control protocols are intentionally excluded from this documentation.
- **Trademarks:** `Saab`, `General Motors`, `GMLAN`, `Tech 2`, `Trionic`, `Aisin`, `Valeo`, `Delphi`, `Freescale`/`NXP`, `Renesas`, `NEC`, `Motorola`, `ESP32`, and all referenced part numbers are trademarks or property of their respective owners and are used nominatively solely for compatibility identification. This project is independent and not affiliated with or endorsed by any manufacturer.
- **Warranty & Safety Disclaimer:** Provided strictly **"AS IS"** without warranty of any kind, express or implied. Users are solely responsible for verifying vehicle wiring, bus termination, fusing, safety interlocks, emissions compliance, lighting/odometer regulations, and off-road or bench validation before operation.
