
> [!CAUTION]
> **Disclaimer:** This software is provided "as is", without warranty of any kind. I am not responsible for any damage, data loss, or other consequences resulting from your use of this project. Use at your own risk.
>

## Support

If you find this project useful and want to fuel more 3AM builds, consider [buying me a coffee / donating via PayPal](https://www.paypal.com/donate/?business=KK8LANY5RT7ZC&no_recurring=0&item_name=to+support+more+3AM+projects&currency_code=USD).








# 2003–2006 Saab 9-3 (9440) MIU Standalone Bench & Sim-Rig Controller Guide

Complete open-source reference for powering, waking, and controlling **every gauge, indicator, warning lamp, and backlight mode** on a **2003–2006 Saab 9-3 Main Instrument Unit (MIU)** from a PC using an **ESP32-S3** and a Single-Wire CAN (SWCAN) transceiver. Built for driving simulators (SimHub, BeamNG.drive, Assetto Corsa, ETS2/ATS), bench testing, and custom cluster swaps.

## 1. System Architecture

```
[ PC Sim (SimHub / Python) ] --(USB Serial 115200)--> [ ESP32-S3 (TWAI) ] --(33.333 kbps SWCAN)--> [ Saab 9-3 MIU ]

```

* **Single Bus Required (I-Bus Only):** The MIU is **not** connected to the 500 kbps P-Bus. Every needle, telltale lamp, LCD gear indicator, backlight, and diagnostic command runs over **33.333 kbps Single-Wire CAN (I-Bus / GMLAN SWCAN)**—making it a direct 1-to-1 match for an ESP32-S3's built-in TWAI (CAN) controller.

* **Self-Contained Stepper Drivers:** The MIU's internal Freescale `MC9S12DG128` handles all microstepping and needle damping automatically.

## 2. Bench Hardware & Wiring

### Required Components

* **2003–2006 Saab 9-3 MIU** (Instrument Cluster)

* **ESP32-S3** development board

* **SWCAN Transceiver:** `TH8056` (8-pin) / `TH8056KDC` (14-pin) or `TLE6255G`

* **12V–13.8V DC Power Supply** (2A minimum) + **1A–2A inline fuse**

* **Resistors:** `1kΩ` + `2kΩ` (5V $\rightarrow$ 3.3V divider on `RXD`) and a **`9.1kΩ` bus load resistor** (required on a bench because there is no car harness load)

### ESP32-S3 $\leftrightarrow$ TH8056 SWCAN Wiring

| Signal | ESP32-S3 Pin | 8-Pin TH8056 | 14-Pin TH8056KDC | Notes | 
| ----- | ----- | ----- | ----- | ----- | 
| **CAN TX** | `GPIO 4` | Pin 1 (`TXD`) | Pin 2 (`TXD`) | 3.3V logic out | 
| **MODE 0** | `GPIO 6` | Pin 2 (`MODE0`) | Pin 3 (`MODE0`) | `HIGH` = Normal, `LOW` = HVWU | 
| **MODE 1** | `GPIO 7` | Pin 3 (`MODE1`) | Pin 4 (`MODE1`) | `HIGH` = Normal/HVWU, `LOW` = Sleep | 
| **CAN RX** | `GPIO 5` | Pin 4 (`RXD`) | Pin 5 (`RXD`) | **5V** $\rightarrow$ **3.3V divider:** `1kΩ` series to `GPIO 5`, `2kΩ` from `GPIO 5` to `GND` | 
| **+12V** | — | Pin 5 (`VBAT`) | Pin 10 (`VBAT`) | Fused `+12V` (required for 12V HVWU wake-up pulse) | 
| **Bus Load** | — | Pin 6 (`LOAD`) | Pin 11 (`LOAD`) | Connect **`9.1kΩ` resistor to GND** on a bench | 
| **I-Bus** | — | Pin 7 (`CANH`) | Pin 12 (`CANH`) | Connects to MIU I-Bus pin | 
| **Ground** | `GND` | Pin 8 (`GND`) | Pins 1, 7, 8, 14 | Common star-ground with 12V PSU and MIU GND | 

### MIU Connector Connections

Verify exact pin numbers against Saab WIS for your model year before applying power:

* **Battery `+30`:** Fused `+12V`

* **Ground (`GND`):** Common bench `GND`

* **I-Bus (SWCAN):** TH8056 `CANH / BUS`

> **Normal Power-Up Chatter:** When `+12V` is first applied, the MIU drives all needles backwards into their mechanical end-stops for \~0.5 s to home them to `0%`. That brief chatter is normal.

## 3. Waking Up & Keeping the MIU Alive

Applying `+12V` alone leaves the MIU asleep. Your controller must run this 3-part lifecycle:

1. **High-Voltage Wake-Up (`HVWU`):**

   * Set `MODE0 = LOW`, `MODE1 = HIGH` (HVWU mode).

   * Transmit an empty CAN frame on **`0x100`** (`DLC = 0`).

   * Wait `25 ms`, then switch back to Normal mode (`MODE0 = HIGH`, `MODE1 = HIGH`).

2. **Ignition & Battery State (`0x060`, `DLC = 3`, every `500 ms`):**

   * `00 60 8A` = **Ignition ON** (`0x8A` $\approx$ 13.8V)

   * `00 A0 8A` = **Engine Running**

   * `00 00 8A` = **Ignition OFF** (puts cluster to sleep)

3. **Virtual Network Keep-Alive (`0x621`, `DLC = 8`, every `3000 ms`):**

   * First frame on wake: `01 FF 00 00 00 00 00 00`

   * Periodic keep-alive: `00 FF 00 00 00 00 00 00`

   * *Sleep:* Stop sending `0x621` and set `0x060` to `00 00 8A`; the MIU sleeps after \~8 seconds.

## 4. Complete I-Bus Control Matrix (Driving Everything on the MIU)

### 4.1 Stepper Gauges (4 Needles)

| Gauge | CAN ID | DLC | Period | Byte / Bit Formula | 
| ----- | ----- | ----- | ----- | ----- | 
| **Tachometer (RPM)** | **`0x108`** | 6 | 50–100 ms | \`b0 | 
| **Speedometer (km/h)** | **`0x108`** | 6 | 50–100 ms | `b3:b4` = 16-bit Big-Endian `km/h * 10` (e.g., `100.0 km/h` $\rightarrow$ `1000` = `0x03E8`) | 
| **Turbo / Boost** *(2.0T/Aero)* | **`0x108`** / **`0x180`** | 6 / 5 | 100 ms | Scaled intake pressure byte (`0x00` = full vacuum, `0x80` = 0 bar, `0xFF` = max boost) | 
| **Coolant Temp** |  | **`0x170`** | 3 | 500 ms | `b1 = temp_C + 40` (e.g., `90°C` $$\rightarrow$$ `130` = `0x82`; `120°C` $$\rightarrow$$ `0xA0` red zone) | 
| **Fuel Level** | **`0x535`** | 3 | 1000 ms | `b1` = fuel level (`0x00` = empty + low-fuel lamp, `0x80` = half, `0xFF` = full) | 

### 4.2 Turn Signals, Exterior Lights & Backlighting

| Function | CAN ID | DLC | Period | Exact Bytes / Bits | 
| ----- | ----- | ----- | ----- | ----- | 
| **Turn Signal Indicators** | **`0x211`** | 4 | On blink | `b2 = 0xA8` (**Left**), `0x54` (**Right**), `0xFC` (**Hazards**), `0x00` (**Off**); `b3 = 0x43` (330 ms blink half-period) | 
| **Turn Stalk State** | **`0x290`** | 5 | 200 ms | `b4 & 0x40` = Left stalk, `b4 & 0x80` = Right stalk | 
| **Exterior Lights & Fogs** | **`0x370`** | 3 | 500 ms | `b1 & 0x80` = **Parking/Headlights ON** (enables gauge backlighting); `b0 & 0x08` = Reverse; `b1 & 0x04` = Front Fog; `b1 & 0x02` = Rear Fog | 
| **High Beam Indicator** | **`0x300`** | 2 | 500 ms | `b1 = 0x10` (Low Beam), `b1 = 0x20` (**High Beam ON**), `0x00` (Off) | 
| **Dimmer & Night Panel** | **`0x460`** | 5 | 1000 ms | `b0 = 0x40` (**Night Panel ON**) / `0x00` (OFF); `b1` = Cluster brightness (`0x00`–`0xFF`); `b2` = Switch brightness; `b3 = 0x03` (Ambient); `b4` = LCD brightness | 

### 4.3 Warning Lamps, Telltales & LCD Gear Display

| Indicator / Telltale | CAN ID | DLC | Period | Trigger Bit(s) | 
| ----- | ----- | ----- | ----- | ----- | 
| **Brake / Handbrake** | **`0x380`** | 6 | 500 ms | `b0 & 0x20` = Brake switch / warning active | 
| **ABS / EBD Warning** | **`0x091`** | 4 | 500 ms | `b1 & 0x80` = Brake active; `b0 & 0x0C` / `b1 & 0x13` = ABS/EBD fault lamps | 
| **ESP / TCS Indicator** | **`0x210`** | 8 | 500 ms | `b0` bits `[6:5]` = `1` or `2` (ESP/TCS off or intervening) | 
| **Check Engine (MIL / CEL)** | **`0x108`** | 6 | 100 ms | `b5 & 0x01` = MIL / Check Engine lamp ON | 
| **Oil Pressure / Coolant** | **`0x108`** | 6 | 100 ms | `b0[2:1]` (`1`/`2`) + `0x170` `b0` flags | 
| **Battery / Alternator** | **`0x140`** | 5 | 500 ms | Charging fault bit when `0x108` engine running is active | 
| **Door / Trunk Ajar** | **`0x490`** | 2 | 500 ms | 5 door/trunk/hood ajar bits (`b0`/`b1`) | 
| **Auto Gear (`P/R/N/D/M`)** | **`0x230`** | 1 | 500 ms | `b0[6:4]` = gear display index (`0`–`7`) | 

> **Note on MY03–MY06 Variants:** Core frames (`0x060`, `0x100`, `0x108`, `0x170`, `0x211`, `0x300`, `0x370`, `0x460`, `0x535`, `0x621`) are shared across 2003–2006 clusters. If a specific warning lamp on your cluster doesn't respond to the standard I-Bus bit above, you can test or drive it directly using **GMLAN `0x24C` DeviceControl (`0xAE`)** below.

## 5. Direct Gauge & Lamp Override via GMLAN (`0x24C` $\rightarrow$ `0x64C`)

For instant bench testing—or a **0%** $\rightarrow$ **100%** $\rightarrow$ **0% startup needle sweep**—the MIU supports GMLAN **DeviceControl (`0xAE`)** over ISO-TP on **`0x24C`** (response on **`0x64C`**):

1. Send `02 10 03` (Initiate Diagnostic Session) to `0x24C` $\rightarrow$ expects `01 50`.

2. Send `01 3E` (TesterPresent) to `0x101` every `2.0 s` to keep the session alive.

3. Send `0xAE <CPID> <Mask> <Data...>` to `0x24C` to override individual needles or telltale lamps directly, then send `02 AE <CPID> 00` (or `01 20` ReturnToNormal) to hand control back to normal I-Bus telemetry.

## 6. ESP32-S3 Sim-Rig Firmware (`miu_sim_controller.ino`)

Flash this to your ESP32-S3. It wakes the MIU, maintains all periodic I-Bus schedules (`0x060`, `0x108`, `0x170`, `0x211`, `0x300`, `0x370`, `0x460`, `0x535`, `0x621`), and accepts simple ASCII commands over USB Serial (`115200` baud) from **SimHub** or **Python**:

* **`G,<rpm>,<kmh>,<coolant_c>,<fuel_pct>,<boost_pct>`** — Update all gauges

* **`L,<left>,<right>,<highbeam>,<fog>,<nightpanel>,<brightness>`** — Update indicators & lighting

* **`W,<cel>,<abs>,<esp>,<brake>`** — Update warning lamps

* **`SWEEP`** — Run a smooth 0% $\rightarrow$ 100% $\rightarrow$ 0% gauge sweep

* **`SLEEP`** / **`WAKE`** — Put the cluster to sleep or wake it up

```
#include <Arduino.h>
#include "driver/twai.h"

// ---------------- Pin Definitions (ESP32-S3) ----------------
static constexpr gpio_num_t PIN_CAN_TX  = GPIO_NUM_4;
static constexpr gpio_num_t PIN_CAN_RX  = GPIO_NUM_5;
static constexpr int        PIN_IBUS_M0 = 6;
static constexpr int        PIN_IBUS_M1 = 7;

// ---------------- Live Simulator State ----------------
struct SimState {
    bool     awake       = true;
    uint16_t rpm         = 850;
    uint16_t kmh10       = 0;     // km/h * 10
    int16_t  coolantC    = 90;
    uint8_t  fuelPct     = 75;
    uint8_t  boostPct    = 50;

    bool     turnLeft    = false;
    bool     turnRight   = false;
    bool     highBeam    = false;
    bool     fogLights   = false;
    bool     nightPanel  = false;
    uint8_t  brightness  = 255;

    bool     warnCel     = false;
    bool     warnAbs     = false;
    bool     warnEsp     = false;
    bool     warnBrake   = false;
} sim;

void setSwcanMode(uint8_t mode) {
    // 0 = Sleep, 1 = Normal, 2 = HVWU
    digitalWrite(PIN_IBUS_M0, (mode == 1) ? HIGH : LOW);
    digitalWrite(PIN_IBUS_M1, (mode == 0) ? LOW  : HIGH);
}

bool sendFrame(uint32_t id, uint8_t dlc, const uint8_t* data) {
    twai_message_t msg = {};
    msg.identifier = id;
    msg.data_length_code = dlc;
    if (dlc > 0 && data) memcpy(msg.data, data, dlc);
    return twai_transmit(&msg, pdMS_TO_TICKS(20)) == ESP_OK;
}

void wakeMiuBus() {
    setSwcanMode(2); // HVWU
    delay(10);
    sendFrame(0x100, 0, nullptr);
    delay(25);
    setSwcanMode(1); // Normal 33.333 kbps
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
    // 0x108: Engine Running + RPM + Speed + CEL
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

    // 100 ms: Fast gauges (RPM, Speed, CEL)
    if (now - t100 >= 100) {
        t100 = now;
        sendFastTelemetry();
    }

    // 330 ms: Turn-signal blink phase (0x211 + 0x290)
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

    // 500 ms: Ignition, Coolant, Lights, Warnings
    if (now - t500 >= 500) {
        t500 = now;
        uint8_t f060[3] = { 0x00, 0xA0, 0x8A }; // Engine Running, 13.8V
        sendFrame(0x060, 3, f060);

        uint8_t f170[3] = { 0x00, (uint8_t)(sim.coolantC + 40), 0x00 };
        sendFrame(0x170, 3, f170);

        uint8_t f300[2] = { 0x00, (uint8_t)(sim.highBeam ? 0x20 : 0x10) };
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

    // 1000 ms: Fuel Level (0x535) + Dimmer & Night Panel (0x460)
    if (now - t1000 >= 1000) {
        t1000 = now;
        uint8_t f535[3] = { 0x00, (uint8_t)((sim.fuelPct * 255) / 100), 0x00 };
        sendFrame(0x535, 3, f535);

        uint8_t f460[5] = {
            (uint8_t)(sim.nightPanel ? 0x40 : 0x00),
            sim.brightness, sim.brightness, 0x03, sim.brightness
        };
        sendFrame(0x460, 5, f460);
    }

    // 3000 ms: VNMF Keep-Alive (0x621)
    if (now - t3000 >= 3000) {
        t3000 = now;
        uint8_t vnmf[8] = { 0x00, 0xFF, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };
        sendFrame(0x621, 8, vnmf);
    }
}

```

## 7. PC Driving Simulator Integration

### Option A: SimHub (Custom Serial Device)

1. In SimHub, go to **Arduino → Custom Serial Devices → Add new serial device**.

2. Select your ESP32-S3 COM port at **`115200` baud**, and add two **Update Messages** (rate `20 Hz`):

   * **Gauges:**

     ```
     'G,' + round([Rpms],0) + ',' + round([SpeedKmh],0) + ',' + round([WaterTemperature],0) + ',' + round([FuelPercent],0) + ',50\n'
     
     ```

   * **Indicators & Lighting:**

     ```
     'L,' + [TurnIndicatorLeft] + ',' + [TurnIndicatorRight] + ',' + [DataCorePlugin.GameRawData.TruckValues.CurrentValues.LightsValues.BeamHigh] + ',0,0,255\n'
     
     ```

### Option B: Python Bench Test Script (`sim_test.py`)

Run this on your PC to verify gauges, turn signals, Night Panel, and warning lamps before launching a game:

```
import time
import serial

PORT = "COM5"  # Change to your ESP32-S3 COM port

with serial.Serial(PORT, 115200, timeout=1) as ser:
    time.sleep(2)
    ser.write(b"SWEEP\n")
    time.sleep(2.5)

    # 3500 RPM, 120 km/h, 90C coolant, 60% fuel, Left blinker + High beam ON
    ser.write(b"G,3500,120,90,60,75\n")
    ser.write(b"L,1,0,1,0,0,255\n")
    ser.write(b"W,1,0,1,0\n")
    time.sleep(4)

    # Toggle Night Panel ON, blinkers OFF
    ser.write(b"L,0,0,0,0,1,128\n")
    time.sleep(3)

    # Idle
    ser.write(b"G,850,0,90,60,50\n")
    ser.write(b"L,0,0,0,0,0,255\n")
    ser.write(b"W,0,0,0,0\n")

```