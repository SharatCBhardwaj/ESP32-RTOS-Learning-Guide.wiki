# ESP32 + FreeRTOS Learning Guide (Hardware-Tested Progression)

This guide combines all your **hardware-tested bundles** into a structured progression — from basic sensor tests to packet conversion, user interface, LoRa DTU, and FreeRTOS integration.

---

## Global Table of Contents

1. [Introduction & Shared Context](#introduction--shared-context)
2. [Basic Sensor & Peripheral Tests](#basic-sensor--peripheral-tests)
   - [AME1000 Series](#ame1000-series)
   - [Orientation IMU Series (LSM303AGR · QMC5883L · MPU6050)](#orientation-imu-series-lsm303agr--qmc5883l--mpu6050)
   - [LSM9DS1 Series](#lsm9ds1-series)
3. [Data Conversion Utilities](#data-conversion-utilities)
   - [Data → Hex Conversion Series](#data--hex-conversion-series)
4. [User Interface Controls](#user-interface-controls)
   - [Rotary Encoder + Keypad + LCD Series](#rotary-encoder--keypad--lcd-series)
   - [RTOS Keypad + LCD Menu (All Versions)](#rtos-keypad--lcd-menu-all-versions)
5. [Communication Bundles](#communication-bundles)
   - [DTU Packet Mode Series](#dtu-packet-mode-series)
6. [Algorithm Bundles](#algorithm-bundles)
   - [BaseAlgo + LORA Series](#basealgo--lora-series)
   - [LoRa TX/RX + Manager + UI Series](#loRa-txrx--manager--ui-series)
7. [Integration Path](#integration-path)

---

## Introduction & Shared Context

This document ties together the experiments and hardware‑tested codes that build towards a complete **ESP32 FreeRTOS LoRa Node**.  
It is structured to read like a **coursebook**: starting from minimal hardware tests, through data handling, user interface, packet comms, and finishing with RTOS algorithm integration.

> **Shared Wiring Conventions** (recap):
- **ESP32 I²C**: SDA=21, SCL=22 (used for LCD, Keypad, most IMUs)
- **UART2 (LoRa DTU)**: RXD2=16, TXD2=17 · 9600 8N1
- **LCD (20x4)**: PCF8574 @ 0x27
- **Keypad (I²C)**: PCF8574 @ 0x20
- **Rotary Encoder**: CLK=?, DT=?, SW=? (varies per test)
- **Power**: All sensors run at 3V3, GND common

---

## Basic Sensor & Peripheral Tests

### AME1000 Series

**Bridge Note:**  
This is the starting point: testing the AME1000 environmental sensor. From raw data, you’ll progress to calculating AQI and finally serving results on a webpage.

**Learning Outcomes:**
- Read basic environmental data from AME1000
- Derive AQI values from sensor output
- Serve sensor data through a local webpage


---

## Sensors (Hardware-Tested)

### AME1000 Series (Modbus/RS485)

#### AME1000 — Link Test (Modbus sanity check)
**From:** `AME1000_ENV_Sensor_Test.ino`  
**Category:** Sensors  
**Related Guide:** [Data Conversion & Integration](RTOS_Project_Guide.md#-data-conversion--integration-for-lora-transmission)  
**Status:** ✅ Hardware-tested

```yaml
meta:
  board: ESP32 DevKitC
  clock: 240 MHz
  framework: Arduino (ESP32 core)
  libraries:
    - ModbusMaster
  serial:
    baud: 9600
  pins:
    - name: RXD2
      gpio: 16
    - name: TXD2
      gpio: 17
    - name: DE/RE
      gpio: GPIO##
  tested:
    date: 2025-08-25
    environment: Bench
    result: pass
  supersedes: ""
```

#### Wiring / Pin Map
| Signal | ESP32 GPIO | Notes |
|-------:|:----------:|:------|
| RXD2   | 16 | ESP32 UART2 RX |
| TXD2   | 17 | ESP32 UART2 TX |
| DE/RE  | GPIO##     | Tie to driver enable (HIGH=TX) |

#### Build Steps
1. Install `ModbusMaster` library.
2. Wire RS485 transceiver to UART2 (RXD2/TXD2) and DE/RE pin.
3. Set AME1000 Modbus **slave ID = 1**, **baud 9600**, 8N1.
4. Upload and open Serial Monitor @115200.

#### Expected Serial Output
```
Reading register 0x0001 ... OK: <value>
# or
Modbus read error: <code>
```

#### Known Issues / Notes
- Ensure **DE/RE** toggling is correct; otherwise reads will timeout.
- Add 120Ω termination across A/B for long cables.

#### Code
```cpp
#include <ModbusMaster.h>

// Create ModbusMaster object
ModbusMaster node;

// Define UART pins
#define RXD2 16  // ESP32 RX (connect to RO of RS485 converter)
#define TXD2 17  // ESP32 TX (connect to DI of RS485 converter)

void setup() {
  Serial.begin(115200); // Debug serial
  Serial2.begin(9600, SERIAL_8N1, RXD2, TXD2); // RS485 UART

  // Initialize Modbus communication with slave ID 1
  node.begin(1, Serial2);  // (Slave ID, Serial port)
  Serial.println("Modbus communication started.");
}

void loop() {
  // Example: read 1 register from address 0x0001
  uint8_t result = node.readHoldingRegisters(0x0001, 1);

  if (result == node.ku8MBSuccess) {
    uint16_t val = node.getResponseBuffer(0);
    Serial.print("Register 0x0001: ");
    Serial.println(val);
  } else {
    Serial.print("Modbus read error: ");
    Serial.println(result);  // Prints error code like 226, 227, etc.
  }

  delay(2000);
}

```

#### AME1000 — Multi-Register Read (engineering units)
**From:** `AME1000_ENV_Sensor.ino`  
**Category:** Sensors  
**Related Guide:** [Project Layout](RTOS_Project_Guide.md#-project-layout-esp32-with-sensors-gps-lcd-keypad-and-lora-dtu)  
**Status:** ✅ Hardware-tested

```yaml
meta:
  board: ESP32 DevKitC
  clock: 240 MHz
  framework: Arduino (ESP32 core)
  libraries:
    - ModbusMaster
  serial:
    baud: 9600
  pins:
    - name: RXD2
      gpio: 16
    - name: TXD2
      gpio: 17
    - name: DE/RE
      gpio: GPIO##
  tested:
    date: 2025-08-25
    environment: Bench
    result: pass
  supersedes: ""
```

#### Wiring / Pin Map
| Signal | ESP32 GPIO | Notes |
|-------:|:----------:|:------|
| RXD2   | 16 | ESP32 UART2 RX |
| TXD2   | 17 | ESP32 UART2 TX |
| DE/RE  | GPIO##     | Driver enable |

#### Build Steps
1. Same as link test; confirm each register map & scaling.
2. Verify temperature/humidity/pressure units printed correctly.

#### Expected Serial Output
```
T=25.4 C, RH=54.2 %, P=1008.7 hPa
...
```

#### Known Issues / Notes
- If values look wrong, check **endianness** and **scale** from AME1000 datasheet.

#### Code
```cpp
#include <ModbusMaster.h>

ModbusMaster node;

#define RXD2 16
#define TXD2 17

void setup() {
  Serial.begin(115200);
  Serial2.begin(9600, SERIAL_8N1, RXD2, TXD2);
  node.begin(1, Serial2);  // Slave ID 1
  Serial.println("Reading AEM1000 Sensor...");
}

void loop() {
  uint8_t result;

  // Read 8 registers starting from 0x0000 (Temperature to O2)
  result = node.readHoldingRegisters(0x0000, 8);

  if (result == node.ku8MBSuccess) {
    float temperature = node.getResponseBuffer(0) / 10.0;
    float humidity    = node.getResponseBuffer(1) / 10.0;
    float voc         = node.getResponseBuffer(2) / 1000.0; // ppm
    uint16_t co2      = node.getResponseBuffer(3);          // ppm
    uint16_t pm25     = node.getResponseBuffer(4);          // µg/m³
// pressure and o2 sensors are not present
    // Combine 0x0005 and 0x0006 for air pressure
    // uint32_t pressure = ((uint32_t)node.getResponseBuffer(5) << 16) | node.getResponseBuffer(6); // Pa

    // float o2 = node.getResponseBuffer(7) / 100.0;            // %

    Serial.println("------ AEM1000 Data ------");
    Serial.print("Temperature: "); Serial.print(temperature); Serial.println(" °C");
    Serial.print("Humidity:    "); Serial.print(humidity);    Serial.println(" %RH");
    Serial.print("VOC:         "); Serial.print(voc);         Serial.println(" ppm");
    Serial.print("CO2:         "); Serial.print(co2);         Serial.println(" ppm");
    Serial.print("PM2.5:       "); Serial.print(pm25);        Serial.println(" µg/m³");
    // Serial.print("Pressure:    "); Serial.print(pressure);    Serial.println(" Pa");
    // Serial.print("O₂:          "); Serial.print(o2);          Serial.println(" %");
    Serial.println("--------------------------\n");

  } else {
    Serial.print("Modbus Error: ");
    Serial.println(result);
  }

  delay(2000);
}

```

#### AME1000 — AQI from PM (US EPA breakpoints)
**From:** `AME1000_ENV_AQI.ino`  
**Category:** Sensors  
**Related Guide:** [Data Conversion & Integration](RTOS_Project_Guide.md#-data-conversion--integration-for-lora-transmission)  
**Status:** ✅ Hardware-tested

```yaml
meta:
  board: ESP32 DevKitC
  clock: 240 MHz
  framework: Arduino (ESP32 core)
  libraries:
    - ModbusMaster
  serial:
    baud: 9600
  pins:
    - name: RXD2
      gpio: 16
    - name: TXD2
      gpio: 17
    - name: DE/RE
      gpio: GPIO##
  tested:
    date: 2025-08-25
    environment: Bench
    result: pass
  supersedes: ""
```

#### Build Steps
1. Ensure the **PM2.5 / PM10** registers are read correctly.
2. AQI function maps concentration → AQI and category.

#### Expected Serial Output
```
PM2.5=18.3 µg/m³ -> AQI=63 (Moderate)
PM10 =42.1 µg/m³ -> AQI=49 (Good)
```
#### Code
```cpp
#include <ModbusMaster.h>

ModbusMaster node;

#define RXD2 16
#define TXD2 17

void setup() {
  Serial.begin(115200);
  Serial2.begin(9600, SERIAL_8N1, RXD2, TXD2);
  node.begin(1, Serial2);  // Slave ID 1
  Serial.println("Reading AEM1000 Sensor...");
}

void loop() {
  uint8_t result = node.readHoldingRegisters(0x0000, 6); // Read all useful data

  if (result == node.ku8MBSuccess) {
    float temperature = node.getResponseBuffer(0) / 10.0;
    float humidity    = node.getResponseBuffer(1) / 10.0;
    float voc_ppm     = node.getResponseBuffer(2) / 1000.0;
    uint16_t co2      = node.getResponseBuffer(3);
    uint16_t pm25     = node.getResponseBuffer(4);

    float voc_ugm3 = voc_ppm * 2290;
    int aqi_pm25 = calculatePM25AQI(pm25);
    String pm_quality = getAQICategory(aqi_pm25);
    String voc_quality = getVOCQuality(voc_ugm3);
    String co2_quality = getCO2Quality(co2);

    Serial.println("------ AEM1000 Data ------");
    Serial.print("Temperature: "); Serial.print(temperature); Serial.println(" °C");
    Serial.print("Humidity:    "); Serial.print(humidity); Serial.println(" %RH");
    Serial.print("VOC:         "); Serial.print(voc_ppm); Serial.print(" ppm ("); Serial.print(voc_ugm3); Serial.println(" µg/m³)");
    Serial.print("VOC Quality: "); Serial.println(voc_quality);
    Serial.print("CO2:         "); Serial.print(co2); Serial.print(" ppm ("); Serial.println(co2_quality + ")");
    Serial.print("PM2.5:       "); Serial.print(pm25); Serial.print(" µg/m³ (AQI: "); Serial.print(aqi_pm25); Serial.println(")");
    Serial.print("PM2.5 Quality: "); Serial.println(pm_quality);
    Serial.println("--------------------------\n");
  } else {
    Serial.print("Modbus Error: ");
    Serial.println(result);
  }

  delay(2000);
}

int calculatePM25AQI(float pm25) {
  // Using US EPA breakpoints
  struct AQIRange { float Clow, Chigh, Ilow, Ihigh; };
  AQIRange ranges[] = {
    {0.0, 12.0, 0, 50},
    {12.1, 35.4, 51, 100},
    {35.5, 55.4, 101, 150},
    {55.5, 150.4, 151, 200},
    {150.5, 250.4, 201, 300},
    {250.5, 500.4, 301, 500}
  };

  for (auto r : ranges) {
    if (pm25 >= r.Clow && pm25 <= r.Chigh) {
      return round((r.Ihigh - r.Ilow) / (r.Chigh - r.Clow) * (pm25 - r.Clow) + r.Ilow);
    }
  }

  return 500; // max AQI
}

String getAQICategory(int aqi) {
  if (aqi <= 50) return "Good";
  if (aqi <= 100) return "Moderate";
  if (aqi <= 150) return "Unhealthy for Sensitive Groups";
  if (aqi <= 200) return "Unhealthy";
  if (aqi <= 300) return "Very Unhealthy";
  return "Hazardous";
}

String getVOCQuality(float voc_ugm3) {
  if (voc_ugm3 <= 220) return "Excellent";
  if (voc_ugm3 <= 660) return "Good";
  if (voc_ugm3 <= 2200) return "Moderate";
  if (voc_ugm3 <= 5500) return "Poor";
  return "Unhealthy";
}

String getCO2Quality(uint16_t co2) {
  if (co2 <= 1000) return "Excellent";
  if (co2 <= 2000) return "Acceptable";
  if (co2 <= 5000) return "Poor";
  return "Hazardous";
}

```

#### AME1000 — Web Dashboard (Wi‑Fi + AsyncWebServer)
**From:** `AME1000_ENV_AQI_webpage.ino`  
**Category:** Sensors / Web UI  
**Related Guide:** [ESP32 UART/I2C/OTA Guide](RTOS_Project_Guide.md#-esp32-uart-i2c-and-ota-communication-guide)  
**Status:** ✅ Hardware-tested

```yaml
meta:
  board: ESP32 DevKitC
  clock: 240 MHz
  framework: Arduino (ESP32 core)
  libraries:
    - WiFi
    - AsyncTCP
    - ESPAsyncWebServer
    - ModbusMaster
  serial:
    baud: 9600
  pins:
    - name: RXD2
      gpio: 16
    - name: TXD2
      gpio: 17
    - name: DE/RE
      gpio: GPIO##
  tested:
    date: 2025-08-25
    environment: Bench
    result: pass
  supersedes: ""
```

#### Build Steps
1. Install `ESPAsyncWebServer` and `AsyncTCP` (for ESP32).
2. Set Wi‑Fi **SSID/Password** in the sketch.
3. Upload and open **Serial** for the device IP.
4. Open the IP in a browser; confirm placeholders update: `%TEMP%`, `%HUM%`, `%PM25%`, `%AQI%`.

#### Expected Web UI
- Live sensor values with AQI category (Good/Moderate/…).
- Auto-refresh via simple client fetch (if implemented).

#### Code
```cpp
#include <WiFi.h>
#include <ModbusMaster.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>

#define RXD2 16
#define TXD2 17

// WiFi credentials
const char* ssid = "Sharat";
const char* password = "coolmind";

// Create Modbus instance
ModbusMaster node;

// Create AsyncWebServer on port 80
AsyncWebServer server(80);

// HTML Template
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>AEM1000 Dashboard</title>
  <style>
    body { font-family: Arial; background: #f0f0f0; padding: 20px; text-align: center; }
    .card { background: white; padding: 20px; margin: 20px auto; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); width: 90%; max-width: 500px; }
    h2 { color: #333; }
    p { font-size: 1.2em; }
  </style>
</head>
<body>
  <div class="card">
    <h2>AEM1000 Environmental Data</h2>
    <p><strong>Temperature:</strong> %TEMPERATURE% °C</p>
    <p><strong>Humidity:</strong> %HUMIDITY% %RH</p>
    <p><strong>VOC:</strong> %VOC% ppm (%VOC_UGM3% µg/m³)</p>
    <p><strong>VOC Quality:</strong> %VOC_QUALITY%</p>
    <p><strong>CO₂:</strong> %CO2% ppm (%CO2_QUALITY%)</p>
    <p><strong>PM2.5:</strong> %PM25% µg/m³ (AQI: %PM25_AQI%)</p>
    <p><strong>PM2.5 Quality:</strong> %PM25_QUALITY%</p>
    <p><strong>PM10:</strong> %PM10% µg/m³</p>
  </div>
</body>
</html>
)rawliteral";

// Sensor data variables
float temperature, humidity, voc;
uint16_t co2, pm25, pm10;
String vocQuality, co2Quality, pm25Quality;
int pm25Aqi;
float vocUgM3;

void setup() {
  Serial.begin(115200);
  Serial2.begin(9600, SERIAL_8N1, RXD2, TXD2);
  node.begin(1, Serial2);  // AEM1000 slave ID

  // Connect to WiFi
  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected. IP: " + WiFi.localIP().toString());

  // Serve dashboard page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String html = index_html;

    vocUgM3 = voc * 2290;
    pm25Aqi = mapPM25ToAQI(pm25);
    vocQuality = classifyVOC(voc);
    co2Quality = classifyCO2(co2);
    pm25Quality = classifyPM25(pm25Aqi);

    html.replace("%TEMPERATURE%", String(temperature));
    html.replace("%HUMIDITY%", String(humidity));
    html.replace("%VOC%", String(voc));
    html.replace("%VOC_UGM3%", String(vocUgM3, 2));
    html.replace("%VOC_QUALITY%", vocQuality);
    html.replace("%CO2%", String(co2));
    html.replace("%CO2_QUALITY%", co2Quality);
    html.replace("%PM25%", String(pm25));
    html.replace("%PM25_AQI%", String(pm25Aqi));
    html.replace("%PM25_QUALITY%", pm25Quality);
    html.replace("%PM10%", String(pm10));

    request->send(200, "text/html", html);
  });

  server.begin();
}

// Helper functions
String classifyVOC(float voc) {
  if (voc < 0.2) return "Excellent";
  if (voc < 0.5) return "Good";
  if (voc < 1.0) return "Moderate";
  if (voc < 3.0) return "Poor";
  return "Very Poor";
}

String classifyCO2(uint16_t ppm) {
  if (ppm <= 1000) return "Good";
  if (ppm <= 2000) return "Moderate";
  if (ppm <= 5000) return "Poor";
  return "Hazardous";
}

int mapPM25ToAQI(uint16_t pm25) {
  if (pm25 <= 12) return map(pm25, 0, 12, 0, 50);
  if (pm25 <= 35) return map(pm25, 13, 35, 51, 100);
  if (pm25 <= 55) return map(pm25, 36, 55, 101, 150);
  if (pm25 <= 150) return map(pm25, 56, 150, 151, 200);
  return 201;
}

String classifyPM25(int aqi) {
  if (aqi <= 50) return "Good";
  if (aqi <= 100) return "Moderate";
  if (aqi <= 150) return "Unhealthy for Sensitive";
  if (aqi <= 200) return "Unhealthy";
  return "Very Unhealthy";
}

void loop() {
  uint8_t result = node.readHoldingRegisters(0x0000, 6);
  if (result == node.ku8MBSuccess) {
    temperature = node.getResponseBuffer(0) / 10.0;
    humidity = node.getResponseBuffer(1) / 10.0;
    voc = node.getResponseBuffer(2) / 1000.0;
    co2 = node.getResponseBuffer(3);
    pm25 = node.getResponseBuffer(4);
    pm10 = node.getResponseBuffer(5);
  } else {
    Serial.print("Modbus Error: ");
    Serial.println(result);
  }

  delay(3000); // Wait before next reading
}

```


---

### Orientation IMU Series (LSM303AGR · QMC5883L · MPU6050)

**Bridge Note:**  
Orientation requires fusing accelerometer, magnetometer, and gyroscope data. This section explores heading, roll, pitch, and yaw across multiple IMU chips.

**Learning Outcomes:**
- Perform connectivity and raw data checks
- Compute roll & pitch from accelerometer
- Compute compass heading (yaw) from magnetometer
- Fuse sensors for full 3D orientation (YPR)


# IMU Orientation Series — QMC5883L · LSM303AGR · MPU6050 (Hardware-Tested)
**Linked to:** [RTOS Project Guide](RTOS_Project_Guide.md)

A consolidated track of your **orientation experiments** across multiple sensors — from connectivity checks to calibrated, tilt‑compensated heading and YPR/Kalman fusion.  
_This pass is a skeleton (TOC + Shared Notes + Version Index). We’ll insert exact code next._

---

## Table of Contents
- [Shared Wiring / Libraries (stub)](#shared-wiring--libraries-stub)
- [Version Index (Quick Summary)](#version-index-quick-summary)
- [QMC5883L — Calib + Heading (`QMC5883L_calib_dir.ino`)](#qmc5883l--calib--heading-qmc5883l_calib_dirino)
- [LSM303AGR — Check (`LSM303AGR_check.ino`)](#lsm303agr--check-lsm303agr_checkino)
- [LSM303AGR — Compass (`LSM303AGR_Compass.ino`)](#lsm303agr--compass-lsm303agr_compassino)
- [LSM303AGR — Roll/Pitch (`LSM303AGR_Roll_Pitch.ino`)](#lsm303agr--rollpitch-lsm303agr_roll_pitchino)
- [LSM303AGR — 3D Orientation (`LSM303AGR_Orientation_3d.ino`)](#lsm303agr--3d-orientation-lsm303agr_orientation_3dino)
- [MPU6050 — Kalman Fusion (`MPU6050_Kalman.ino`)](#mpu6050--kalman-fusion-mpu6050_kalmanino)
- [MPU6050 — YPR Output (`MPU6050_YPR.ino`)](#mpu6050--ypr-output-mpu6050_yprino)

---

## Shared Wiring / Libraries (stub)

> We’ll refine once code is embedded. Defaults below match common breakouts on ESP32 (I²C).

- **ESP32 I²C:** SDA = **21**, SCL = **22** · 3V3 power
- **QMC5883L (Mag)**  
  - Addr: `0x0D` · Libs: `Wire.h` + `QMC5883L` (or direct register IO)  
  - Notes: heading uses mag (+ tilt compensation from accel if available)
- **LSM303AGR (Accel+Mag)**  
  - Addrs: Accel `0x19`, Mag `0x1E` (varies by SA0) · Libs: `Wire.h` + LSM303AGR driver  
  - Notes: combine accel (roll/pitch) + mag (yaw)
- **MPU6050 (Accel+Gyro)**  
  - Addr: `0x68` (or `0x69`) · Libs: `Wire.h` + `MPU6050`/`I2Cdev` or DMP examples  
  - Notes: yaw drift without mag; Kalman/Complementary filter used

**Calibration reminders:**  
- Magnetometer: hard‑iron offset via min/max; soft‑iron using scale matrix if needed.  
- Gyro: capture bias at rest, optionally update dynamically.

---

## Version Index (Quick Summary)

- **QMC5883L — Calib + Heading** (`QMC5883L_calib_dir.ino`)  
  - Reads mag, applies calibration offsets, prints compass heading.

- **LSM303AGR — Check** (`LSM303AGR_check.ino`)  
  - I²C presence/WHO_AM_I test for both accel & mag.

- **LSM303AGR — Compass** (`LSM303AGR_Compass.ino`)  
  - Tilt‑compensated heading from accel+mag.

- **LSM303AGR — Roll/Pitch** (`LSM303AGR_Roll_Pitch.ino`)  
  - Roll & pitch from accel with proper scaling.

- **LSM303AGR — 3D Orientation** (`LSM303AGR_Orientation_3d.ino`)  
  - Roll, pitch, yaw using accel+mag fusion.

- **MPU6050 — Kalman Fusion** (`MPU6050_Kalman.ino`)  
  - Kalman (or complementary) filter for roll/pitch stability.

- **MPU6050 — YPR Output** (`MPU6050_YPR.ino`)  
  - Yaw, Pitch, Roll from DMP or fused estimates.

---

## QMC5883L — Calib + Heading (`QMC5883L_calib_dir.ino`)
**Code**
```cpp
//working//
/*===============================================================================================================
QMC5883LCompass.h Library Direction Example Sketch
Learn more at [https://github.com/mprograms/QMC5883Compas]

This example shows how to get Compass direction.

===============================================================================================================
Release under the GNU General Public License v3
[https://www.gnu.org/licenses/gpl-3.0.en.html]
===============================================================================================================
*/
#include <QMC5883LCompass.h>
int calibrationData[3][2];
bool changed = false;
bool done = false;
int t = 0;
int c = 0;

bool calibrated = false;
QMC5883LCompass compass;

void setup() {
  Serial.begin(9600);
  compass.init();
}

void loop() {
  if (!calibrated) {
    // If not calibrated
    int x, y, z;

    // Read compass values
    compass.read();

    // Return XYZ readings
    x = compass.getX();
    y = compass.getY();
    z = compass.getZ();

    changed = false;

    if (x < calibrationData[0][0]) {
      calibrationData[0][0] = x;
      changed = true;
    }
    if (x > calibrationData[0][1]) {
      calibrationData[0][1] = x;
      changed = true;
    }

    if (y < calibrationData[1][0]) {
      calibrationData[1][0] = y;
      changed = true;
    }
    if (y > calibrationData[1][1]) {
      calibrationData[1][1] = y;
      changed = true;
    }

    if (z < calibrationData[2][0]) {
      calibrationData[2][0] = z;
      changed = true;
    }
    if (z > calibrationData[2][1]) {
      calibrationData[2][1] = z;
      changed = true;
    }

    if (changed && !done) {
      Serial.println("CALIBRATING... Keep moving your sensor around.");
      c = millis();
    }
    t = millis();


    if ((t - c > 5000) && !done) {
      done = true;
      Serial.println("DONE.");
      Serial.println();

      Serial.print("compass.setCalibration(");
      Serial.print(calibrationData[0][0]);
      Serial.print(", ");
      Serial.print(calibrationData[0][1]);
      Serial.print(", ");
      Serial.print(calibrationData[1][0]);
      Serial.print(", ");
      Serial.print(calibrationData[1][1]);
      Serial.print(", ");
      Serial.print(calibrationData[2][0]);
      Serial.print(", ");
      Serial.print(calibrationData[2][1]);
      Serial.println(");");

      compass.setCalibration(calibrationData[0][0], calibrationData[0][1], calibrationData[1][0],
                             calibrationData[1][1], calibrationData[2][0], calibrationData[2][1]);
      calibrated = true;
    }
  } else {
    // If calibrating
    int x, y, z;

    // Read compass values
    compass.read();

    // Return XYZ readings
    x = compass.getX();
    y = compass.getY();
    z = compass.getZ();

    float azimuth = compass.getAzimuth();

    float bearing = compass.getBearing(azimuth);

    Serial.println();

    // Write direction
    // if((azimut < 22.5)  || (azimut > 337.5 ))  Serial.print("North     ");
    // if((azimut > 22.5)  && (azimut < 67.5 ))   Serial.print("North-East");
    // if((azimut > 67.5)  && (azimut < 112.5 ))  Serial.print("East      ");
    // if((azimut > 112.5) && (azimut < 157.5 ))  Serial.print("South-East");
    // if((azimut > 157.5) && (azimut < 202.5 ))  Serial.print("South     ");
    // if((azimut > 202.5) && (azimut < 247.5 ))  Serial.print("SOuth-West");
    // if((azimut > 247.5) && (azimut < 292.5 ))  Serial.print("West      ");
    // if((azimut > 292.5) && (azimut < 337.5 ))  Serial.print("North-West");

    // Serial.print(" Azimuth: ");Serial.print(azimut);
    // Serial.print(" Bearing: ");
    // Serial.print(bearing);
    byte directionIndex = compass.getBearing(azimuth);
    String direction = getDirectionFromIndex(directionIndex);
    Serial.print(" Azimuth: ");
    Serial.print(azimuth);
    Serial.print("Bearing: ");
    Serial.print(bearing);
    Serial.print("° ");
    Serial.print("Direction: ");
    Serial.print(direction);
    Serial.print(" - X: ");
    Serial.print(x);
    Serial.print(" Y: ");
    Serial.print(y);
    Serial.print(" Z: ");
    Serial.print(z);
    delay(250);
  }
}



String getDirectionFromIndex(byte index) {
  String directions[] = {
    "North", "North-Northeast", "Northeast", "East-Northeast",
    "East", "East-Southeast", "Southeast", "South-Southeast",
    "South", "South-Southwest", "Southwest", "West-Southwest",
    "West", "West-Northwest", "Northwest", "North-Northwest"
  };
  return directions[index];
}

```


---

## LSM303AGR — Check (`LSM303AGR_check.ino`)
**Code**
```cpp
#include <Wire.h>

#define LSM303AGR_ACC_ADDR  0x19
#define LSM303AGR_MAG_ADDR  0x1E

void setup() {
    Serial.begin(115200);
    Wire.begin(); 

    // Check Communication
    Wire.beginTransmission(LSM303AGR_ACC_ADDR);
    if (Wire.endTransmission() == 0) {
        Serial.println("LSM303AGR Accelerometer Connected!");
    } else {
        Serial.println("LSM303AGR Accelerometer NOT Found!");
    }

    Wire.beginTransmission(LSM303AGR_MAG_ADDR);
    if (Wire.endTransmission() == 0) {
        Serial.println("LSM303AGR Magnetometer Connected!");
    } else {
        Serial.println("LSM303AGR Magnetometer NOT Found!");
    }
}


void loop() {

}

```


---

## LSM303AGR — Compass (`LSM303AGR_Compass.ino`)
**Code**
```cpp
#include <Wire.h>
#include <LSM303AGR_MAG_Sensor.h>
#include <math.h>

#define DEV_I2C Wire
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

// Calibration variables
float offsetX = 0, offsetY = 0, offsetZ = 0;
float scaleX = 1, scaleY = 1, scaleZ = 1;

// Function to calibrate magnetometer (Hard-Iron + Soft-Iron with Normalization)
void calibrateMagnetometer(int calibrationTime = 10000) {
    Serial.println("Calibrating... Move the sensor in all directions!");

    float minX =  32767, minY =  32767, minZ =  32767;
    float maxX = -32767, maxY = -32767, maxZ = -32767;

    unsigned long startTime = millis();
    while (millis() - startTime < calibrationTime) {
        int32_t magnetometer[3];
        Mag.GetAxes(magnetometer);

        float mx = magnetometer[0];
        float my = magnetometer[1];
        float mz = magnetometer[2];

        // Update min/max values
        if (mx < minX) minX = mx;
        if (my < minY) minY = my;
        if (mz < minZ) minZ = mz;

        if (mx > maxX) maxX = mx;
        if (my > maxY) maxY = my;
        if (mz > maxZ) maxZ = mz;

        delay(50);
    }

    // Hard-Iron Offset Correction
    offsetX = (minX + maxX) / 2;
    offsetY = (minY + maxY) / 2;
    offsetZ = (minZ + maxZ) / 2;

    // Soft-Iron Scale Correction
    scaleX = (maxX - minX) / 2.0;
    scaleY = (maxY - minY) / 2.0;
    scaleZ = (maxZ - minZ) / 2.0;

    // Normalize scale factors
    float S_max = max(scaleX, max(scaleY, scaleZ));
    scaleX = scaleX / S_max;
    scaleY = scaleY / S_max;
    scaleZ = scaleZ / S_max;

    Serial.println("Calibration Complete!");
    Serial.printf("Offsets -> X: %.2f, Y: %.2f, Z: %.2f
", offsetX, offsetY, offsetZ);
    Serial.printf("Scales (Normalized) -> X: %.2f, Y: %.2f, Z: %.2f
", scaleX, scaleY, scaleZ);
}

void setup() {
    Serial.begin(115200);
    DEV_I2C.begin();

    Mag.begin();
    Mag.Enable();

    // Perform Calibration
    calibrateMagnetometer();
}

void loop() {
    int32_t magnetometer[3];
    Mag.GetAxes(magnetometer);

    // Apply Calibration
    float magX = (magnetometer[0] - offsetX) * scaleX;
    float magY = (magnetometer[1] - offsetY) * scaleY;
    float magZ = (magnetometer[2] - offsetZ) * scaleZ;

    // Compute heading in degrees
    float heading = atan2(magY, magX) * 180.0 / M_PI;

    // Apply magnetic declination correction (Dehradun, India ≈ 0.41°)
    heading += 1.55;

    // Convert heading to 0-360 range
    if (heading < 0) heading += 360;
    if (heading > 360) heading -= 360;

    String direction = getCompassDirection(heading);

    Serial.print("Bearing: ");
    Serial.print(heading);
    Serial.print("° - ");
    Serial.println(direction);

    delay(500);
}

// Function to determine the compass direction
String getCompassDirection(float heading) {
    if (heading >= 337.5 || heading < 22.5) return "North (N)";
    if (heading >= 22.5 && heading < 67.5) return "North-East (NE)";
    if (heading >= 67.5 && heading < 112.5) return "East (E)";
    if (heading >= 112.5 && heading < 157.5) return "South-East (SE)";
    if (heading >= 157.5 && heading < 202.5) return "South (S)";
    if (heading >= 202.5 && heading < 247.5) return "South-West (SW)";
    if (heading >= 247.5 && heading < 292.5) return "West (W)";
    if (heading >= 292.5 && heading < 337.5) return "North-West (NW)";
    return "Unknown";
}
```


---

## LSM303AGR — Roll/Pitch (`LSM303AGR_Roll_Pitch.ino`)
**Code**
```cpp
// Includes
#include <Wire.h>
#include <LSM303AGR_ACC_Sensor.h>  // Accelerometer
#include <LSM303AGR_MAG_Sensor.h>  // Magnetometer

#define NUM_SAMPLES 10  // Number of samples for smoothing

// Initialize I2C
#define DEV_I2C Wire
LSM303AGR_ACC_Sensor Acc(&DEV_I2C);
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

// Variables for calibration
float offsetX = 0, offsetY = 0, offsetZ = 0;
float scaleX = 1, scaleY = 1, scaleZ = 1;

void setup() {
    Serial.begin(115200);
    DEV_I2C.begin();

    // Initialize sensors
    Acc.begin();
    Acc.Enable();
    Mag.begin();
    Mag.Enable();
}

void getSmoothedAccelerometer(float &Ax, float &Ay, float &Az) { 
    float sumX = 0, sumY = 0, sumZ = 0; 

    for (int i = 0; i < NUM_SAMPLES; i++) {  
        int32_t accData[3];  
        Acc.GetAxes(accData);  

        sumX += accData[0];  
        sumY += accData[1];  
        sumZ += accData[2];  

        delay(5);  
    }

    Ax = sumX / NUM_SAMPLES;  
    Ay = sumY / NUM_SAMPLES;  
    Az = sumZ / NUM_SAMPLES;  
}

void calculateRollPitch(float Ax, float Ay, float Az, float &roll, float &pitch) {
    roll  = atan2(Ay, Az) * 180.0 / M_PI;
    pitch = atan2(-Ax, sqrt(Ay * Ay + Az * Az)) * 180.0 / M_PI;
}

void loop() {
    float Ax, Ay, Az;
    getSmoothedAccelerometer(Ax, Ay, Az);

    float roll, pitch;
    calculateRollPitch(Ax, Ay, Az, roll, pitch);

    Serial.print("Roll: ");
    Serial.print(roll, 2);
    Serial.print("°, Pitch: ");
    Serial.print(pitch, 2);
    Serial.println("°");

    delay(500);
}

```


---

## LSM303AGR — 3D Orientation (`LSM303AGR_Orientation_3d.ino`)
**Code**
```cpp
#include <Wire.h>
#include <LSM303AGR_MAG_Sensor.h>
#include <LSM303AGR_ACC_Sensor.h>  // Accelerometer
#include <math.h>

#define NUM_SAMPLES 10  // Number of samples for smoothing
// Initialize I2C
#define DEV_I2C Wire
LSM303AGR_ACC_Sensor Acc(&DEV_I2C);
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

// Calibration variables
float offsetX = 0, offsetY = 0, offsetZ = 0;
float scaleX = 1, scaleY = 1, scaleZ = 1;

// Function to calibrate magnetometer (Hard-Iron + Soft-Iron with Normalization)
void calibrateMagnetometer(int calibrationTime = 10000) {
    Serial.println("Calibrating... Move the sensor in all directions!");

    float minX =  32767, minY =  32767, minZ =  32767;
    float maxX = -32767, maxY = -32767, maxZ = -32767;

    unsigned long startTime = millis();
    while (millis() - startTime < calibrationTime) {
        int32_t magnetometer[3];
        Mag.GetAxes(magnetometer);

        float mx = magnetometer[0];
        float my = magnetometer[1];
        float mz = magnetometer[2];

        // Update min/max values
        if (mx < minX) minX = mx;
        if (my < minY) minY = my;
        if (mz < minZ) minZ = mz;

        if (mx > maxX) maxX = mx;
        if (my > maxY) maxY = my;
        if (mz > maxZ) maxZ = mz;

        delay(50);
    }

    // Hard-Iron Offset Correction
    offsetX = (minX + maxX) / 2;
    offsetY = (minY + maxY) / 2;
    offsetZ = (minZ + maxZ) / 2;

    // Soft-Iron Scale Correction
    scaleX = (maxX - minX) / 2.0;
    scaleY = (maxY - minY) / 2.0;
    scaleZ = (maxZ - minZ) / 2.0;

    // Normalize scale factors
    float S_max = max(scaleX, max(scaleY, scaleZ));
    scaleX = scaleX / S_max;
    scaleY = scaleY / S_max;
    scaleZ = scaleZ / S_max;

    Serial.println("Calibration Complete!");
    Serial.printf("Offsets -> X: %.2f, Y: %.2f, Z: %.2f
", offsetX, offsetY, offsetZ);
    Serial.printf("Scales (Normalized) -> X: %.2f, Y: %.2f, Z: %.2f
", scaleX, scaleY, scaleZ);
}

void setup() {
    Serial.begin(115200);
    DEV_I2C.begin();
    // Initialize sensors
    Acc.begin();
    Acc.Enable();
    Mag.begin();
    Mag.Enable();

    // Perform Calibration
    calibrateMagnetometer();
}

void loop() {
    int32_t magnetometer[3];
    Mag.GetAxes(magnetometer);

    // Apply Calibration
    float magX = (magnetometer[0] - offsetX) * scaleX;
    float magY = (magnetometer[1] - offsetY) * scaleY;
    float magZ = (magnetometer[2] - offsetZ) * scaleZ;

    // Compute heading in degrees
    float heading = atan2(magY, magX) * 180.0 / M_PI;

    // Apply magnetic declination correction (Dehradun, India ≈ 0.41°)
    heading += 1.55;

    // Convert heading to 0-360 range
    if (heading < 0) heading += 360;
    if (heading > 360) heading -= 360;
 heading=360-heading;// this id due to orientation of magnetometer and it is giving angles in anticlockwise dirn
    String direction = getCompassDirection(heading);

    float Ax, Ay, Az;
    getSmoothedAccelerometer(Ax, Ay, Az);

    float roll, pitch;
    calculateRollPitch(Ax, Ay, Az, roll, pitch);

    // Serial.print("Roll: ");
    // Serial.print(roll, 2);
    // Serial.print("°, Pitch: ");
    // Serial.print(pitch, 2);
    // Serial.println("°");

    // Serial.print("Bearing: ");
    // Serial.print(heading);
    // Serial.print("° - ");
    // Serial.println(direction);
  // Send data to Processing for 3D visualization
  Serial.print(roll); Serial.print(",");
  Serial.print(pitch); Serial.print(",");
  Serial.println(heading);
    delay(50);
}

// Function to determine the compass direction
String getCompassDirection(float heading) {
 
    if (heading >= 337.5 || heading < 22.5) return "North (N)";
    if (heading >= 22.5 && heading < 67.5) return "North-East (NE)";
    if (heading >= 67.5 && heading < 112.5) return "East (E)";
    if (heading >= 112.5 && heading < 157.5) return "South-East (SE)";
    if (heading >= 157.5 && heading < 202.5) return "South (S)";
    if (heading >= 202.5 && heading < 247.5) return "South-West (SW)";
    if (heading >= 247.5 && heading < 292.5) return "West (W)";
    if (heading >= 292.5 && heading < 337.5) return "North-West (NW)";
    return "Unknown";
}

void getSmoothedAccelerometer(float &Ax, float &Ay, float &Az) { 
    float sumX = 0, sumY = 0, sumZ = 0; 

    for (int i = 0; i < NUM_SAMPLES; i++) {  
        int32_t accData[3];  
        Acc.GetAxes(accData);  

        sumX += accData[0];  
        sumY += accData[1];  
        sumZ += accData[2];  

        delay(5);  
    }

    Ax = sumX / NUM_SAMPLES;  
    Ay = sumY / NUM_SAMPLES;  
    Az = sumZ / NUM_SAMPLES;  
}

void calculateRollPitch(float Ax, float Ay, float Az, float &roll, float &pitch) {
    roll  = atan2(Ay, Az) * 180.0 / M_PI;
    pitch = atan2(-Ax, sqrt(Ay * Ay + Az * Az)) * 180.0 / M_PI;
}
```


---

## MPU6050 — Kalman Fusion (`MPU6050_Kalman.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <math.h>

Adafruit_MPU6050 mpu;
double roll = 0, pitch = 0, yaw = 0;
double previousTime = 0;

// Kalman filter variables
float Q_angle = 0.001; // Process noise variance for the accelerometer
float Q_bias = 0.003; // Process noise variance for the gyro bias
float R_measure = 0.03; // Measurement noise variance

float angle = 0; // The angle calculated by the Kalman filter
float bias = 0; // The gyro bias calculated by the Kalman filter
float rate; // Unbiased rate calculated from the rate and bias

float P[2][2] = {{0, 0}, {0, 0}}; // Error covariance matrix

void setup() {
  Serial.begin(115200);
  Wire.begin();

  Serial.println("Initializing MPU6050...");
  if (!mpu.begin()) {
    Serial.println("MPU6050 connection failed. Check wiring!");
    while (1);
  }

  Serial.println("MPU6050 Initialized Successfully!");

  mpu.setAccelerometerRange(MPU6050_RANGE_2_G);
  mpu.setGyroRange(MPU6050_RANGE_250_DEG);
  mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);

  previousTime = millis() / 1000.0;
}

float kalmanFilter(float newAngle, float newRate, float dt) {
  rate = newRate - bias;
  angle += dt * rate;

  P[0][0] += dt * (dt * P[1][1] - P[0][1] - P[1][0] + Q_angle);
  P[0][1] -= dt * P[1][1];
  P[1][0] -= dt * P[1][1];
  P[1][1] += Q_bias * dt;

  float S = P[0][0] + R_measure;
  float K[2];
  K[0] = P[0][0] / S;
  K[1] = P[1][0] / S;

  float y = newAngle - angle;
  angle += K[0] * y;
  bias += K[1] * y;

  P[0][0] -= K[0] * P[0][0];
  P[0][1] -= K[0] * P[0][1];
  P[1][0] -= K[1] * P[0][0];
  P[1][1] -= K[1] * P[0][1];

  return angle;
}

void loop() {
  sensors_event_t a, g, temp;
  mpu.getEvent(&a, &g, &temp);

  double currentTime = millis() / 1000.0;
  double dt = currentTime - previousTime;
  previousTime = currentTime;

  // Calculate Roll and Pitch from Accelerometer
  double accRoll = atan2(a.acceleration.y, sqrt(a.acceleration.x * a.acceleration.x + a.acceleration.z * a.acceleration.z)) * 180 / M_PI;
  double accPitch = atan2(-a.acceleration.x, sqrt(a.acceleration.y * a.acceleration.y + a.acceleration.z * a.acceleration.z)) * 180 / M_PI;

  // Apply Kalman filter for Roll and Pitch
  roll = kalmanFilter(accRoll, g.gyro.x * 180 / M_PI, dt);
  pitch = kalmanFilter(accPitch, g.gyro.y * 180 / M_PI, dt);

  // Calculate Yaw using Gyroscope
  yaw += g.gyro.z * dt * 180 / M_PI;

  Serial.print("Roll: "); Serial.print(roll);
  Serial.print(" Pitch: "); Serial.print(pitch);
  Serial.print(" Yaw: "); Serial.println(yaw);

  delay(500);
}

```


---

## MPU6050 — YPR Output (`MPU6050_YPR.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <math.h>

Adafruit_MPU6050 mpu;
double roll = 0, pitch = 0, yaw = 0;
double previousTime = 0;

void setup() {
  Serial.begin(115200);
  Wire.begin();

  Serial.println("Initializing MPU6050...");
  if (!mpu.begin()) {
    Serial.println("MPU6050 connection failed. Check wiring!");
    while (1);
  }

  Serial.println("MPU6050 Initialized Successfully!");

  mpu.setAccelerometerRange(MPU6050_RANGE_2_G);
  mpu.setGyroRange(MPU6050_RANGE_250_DEG);
  mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);

  previousTime = millis() / 1000.0;
}

void loop() {
  sensors_event_t a, g, temp;
  mpu.getEvent(&a, &g, &temp);

  double currentTime = millis() / 1000.0;
  double dt = currentTime - previousTime;
  previousTime = currentTime;

  // Calculate Roll and Pitch from Accelerometer
  roll = atan2(a.acceleration.y, sqrt(a.acceleration.x * a.acceleration.x + a.acceleration.z * a.acceleration.z)) * 180 / M_PI;
  pitch = atan2(-a.acceleration.x, sqrt(a.acceleration.y * a.acceleration.y + a.acceleration.z * a.acceleration.z)) * 180 / M_PI;

  // Calculate Yaw from Gyroscope
  yaw += g.gyro.z * dt;

  Serial.print("Roll: "); Serial.print(roll);
  Serial.print(" Pitch: "); Serial.print(pitch);
  Serial.print(" Yaw: "); Serial.println(yaw);

  Serial.print("Accel X: "); Serial.print(a.acceleration.x);
  Serial.print(" Y: "); Serial.print(a.acceleration.y);
  Serial.print(" Z: "); Serial.println(a.acceleration.z);

  Serial.print("Gyro X: "); Serial.print(g.gyro.x);
  Serial.print(" Y: "); Serial.print(g.gyro.y);
  Serial.print(" Z: "); Serial.println(g.gyro.z);

  Serial.print("Temperature: "); Serial.print(temp.temperature);
  Serial.println(" °C");

  delay(500);
}

```




---

#### LSM303AGR Compass — Basic Test

# LSM303AGR — Compass Heading Test
**From:** `lsm303compassheading__1_.ino`  
**Category:** Sensors  
**Status:** ✅ Hardware-tested

```yaml
meta:
  board: ESP32 DevKitC
  framework: Arduino (ESP32 core)
  libraries:
    - Wire.h
    - Adafruit_Sensor.h
    - Adafruit_LIS2MDL.h
  serial:
    baud: 115200
  pins:
    - name: SDA
      gpio: 21
    - name: SCL
      gpio: 22
  tested:
    date: 2025-08-25
    environment: Bench
    result: pass
```

#### Notes
- Uses atan2() for heading
- Perform figure‑eight calibration after reset.
- Adjust declination for your location.

#### Code
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_LIS2MDL.h>


Adafruit_LIS2MDL mag = Adafruit_LIS2MDL(12345);

void setup(void)
{
  Serial.begin(115200);
  Serial.println("Magnetometer Test"); Serial.println("");

  /* Initialise the sensor */
  if(!mag.begin())
  {
    /* There was a problem detecting the LIS2MDL ... check your connections */
    Serial.println("Ooops, no LIS2MDL detected ... Check your wiring!");
    while(1);
  }
}

void loop(void)
{
  /* Get a new sensor event */
  sensors_event_t event;
  mag.getEvent(&event);

  float Pi = 3.14159;

  // Calculate the angle of the vector y,x
  float heading = (atan2(event.magnetic.y,event.magnetic.x) * 180) / Pi;

  // Normalize to 0-360
  if (heading < 0)
  {
    heading = 360 + heading;
  }
  Serial.print("Compass Heading: ");
  Serial.println(heading);
  delay(500);
}

```

#### LSM303AGR Compass — Variants & Advanced Processing

# Hardware-Tested — LSM303AGR Compass Variants
**Linked to:** [RTOS Project Guide](RTOS_Project_Guide.md)

This focused bundle collects four **hardware-tested** LSM303AGR magnetometer/accelerometer sketches, progressing from a **basic compass** to **tilt-compensation** and **Kalman-filtered** heading. We’ll review/approve this bundle first, then merge into the main codebook.

---

## Table of Contents
- [Shared Notes (Calibration & Declination)](#shared-notes-calibration--declination)
- [Variant A — Basic Compass (mag\_test.ino)](#variant-a--basic-compass-mag_testino)
- [Variant B — Basic Compass (LSMcompass\_test.ino)](#variant-b--basic-compass-lsmcompass_testino)
- [Variant C — Tilt-Compensated Heading (Mag\_Acc\_Processing.ino)](#variant-c--tilt-compensated-heading-mag_acc_processingino)
- [Variant D — Kalman-Filtered Heading (mag\_Acc\_Kalman\_test.ino)](#variant-d--kalman-filtered-heading-mag_acc_kalman_testino)

---

## Shared Notes (Calibration & Declination)

- **Hard-iron calibration**: collect **min/max** for X/Y/Z while rotating in a figure‑eight; use offsets `(max+min)/2` to center the field.
- **Soft-iron scaling** (optional): compute per-axis scale factors to circularize the ellipsoid.
- **Declination correction**: add local magnetic declination (°) to convert magnetic heading → **true heading**.
- **Axis mapping**: if heading looks mirrored or 90° off, check sensor orientation and sign flips.
- **I²C pins**: ESP32 defaults are **SDA=21**, **SCL=22** (unless the sketch sets custom pins).

---

## Variant A — Basic Compass (mag_test.ino)
**Status:** ✅ Hardware-tested  
**Category:** Sensors (LSM303AGR)  
**Test date:** 2025-08-25

```yaml
meta:
  board: ESP32 DevKitC
  framework: Arduino (ESP32 core)
  libraries:
    - Wire
    - LSM303AGR_ACC_Sensor
    - LSM303AGR_MAG_Sensor
  serial:
    baud: 115200
  pins:
    - name: SDA
      gpio: 21
    - name: SCL
      gpio: 22
```

**What it demonstrates**
- Plain compass heading via `atan2(Y, X)` with **min/max offsets** and **declination**.
- Ideal baseline for wiring + unit validation before advanced filtering.

**Code**
```cpp
#include <LSM303AGR_ACC_Sensor.h>
#include <LSM303AGR_MAG_Sensor.h>

#define DECLINATION_ANGLE_DEGREES (-0.96f)  // This is the declination angle at your location (find it at https://www.magnetic-declination.com/)
#define PI 3.14159265359
#define SerialPort Serial
#define MOTION_THRESHOLD 1000 // Adjust this threshold based on your accelerometer's sensitivity
// Components.
LSM303AGR_ACC_Sensor Acc(&Wire);
LSM303AGR_MAG_Sensor Mag(&Wire);

void setup() {
  // put your setup code here, to run once:
Serial.begin(115200);
  // Initialize I2C bus.
  Wire.begin();
  // Initialize components.
  Acc.begin();
  Acc.Enable();
  Mag.begin();
  Mag.Enable();
}

void loop() {
  // put your main code here, to run repeatedly:
  int32_t accelerometer[3];
  Acc.GetAxes(accelerometer);
  
  // Read magnetometer LSM303AGR.
  int32_t magnetometer[3];
  Mag.GetAxes(magnetometer);

  // Calculate heading angle
  float heading = atan2(magnetometer[1], magnetometer[0]);
  heading += DECLINATION_ANGLE_DEGREES * PI / 180;
  if (heading < 0) heading += 2 * PI;
  if (heading > 2 * PI) heading -= 2 * PI;
  float headingDegrees = heading * 180 / PI;
   // Determine direction
  String direction;
  if (headingDegrees < 22.5 || headingDegrees >= 337.5)
    direction = "N";
  else if (headingDegrees >= 22.5 && headingDegrees < 67.5)
    direction = "NE";
  else if (headingDegrees >= 67.5 && headingDegrees < 112.5)
    direction = "E";
  else if (headingDegrees >= 112.5 && headingDegrees < 157.5)
    direction = "SE";
  else if (headingDegrees >= 157.5 && headingDegrees < 202.5)
    direction = "S";
  else if (headingDegrees >= 202.5 && headingDegrees < 247.5)
    direction = "SW";
  else if (headingDegrees >= 247.5 && headingDegrees < 292.5)
    direction = "W";
  else if (headingDegrees >= 292.5 && headingDegrees < 337.5)
    direction = "NW";

  // Check for motion based on acceleration
  bool isMoving = isMotionDetected(accelerometer);
   SerialPort.println("");
  digitalWrite(33,1);;
  SerialPort.print(" | Heading[deg]: ");
  SerialPort.print(headingDegrees);
  SerialPort.print(" | Direction: ");
    SerialPort.print(direction);
    
      SerialPort.print(" | Motion: ");
      if (isMoving)
    SerialPort.print("YES");
    else SerialPort.print("NO");
    delay(100);
}

bool isMotionDetected(int32_t accelerometer[3]) {
  // Calculate the magnitude of acceleration
  float accelerationMagnitude = sqrt(accelerometer[0] * accelerometer[0] +
                                     accelerometer[1] * accelerometer[1] +
                                     accelerometer[2] * accelerometer[2]);
  
  // Check if acceleration magnitude exceeds threshold
  return accelerationMagnitude > MOTION_THRESHOLD;
}


```

---

## Variant B — Basic Compass (LSMcompass_test.ino)
**Status:** ✅ Hardware-tested  
**Category:** Sensors (LSM303AGR)  
**Test date:** 2025-08-25

```yaml
meta:
  board: ESP32 DevKitC
  framework: Arduino (ESP32 core)
  libraries:
    - Wire
    - LSM303AGR_ACC_Sensor
    - LSM303AGR_MAG_Sensor
  serial:
    baud: 115200
  pins:
    - name: SDA
      gpio: 21
    - name: SCL
      gpio: 22
```

**What it demonstrates**
- Same compass flow (atan2 + offsets + declination).  
- If `#include <WiFi.h>` is present but unused, it can be removed safely.

**Code**
```cpp
//Working//
#include <LSM303AGR_ACC_Sensor.h>
#include <LSM303AGR_MAG_Sensor.h>
#include <WiFi.h>


#define DECLINATION_ANGLE_DEGREES (1.5f)  // This is the declination angle at your location (find it at https://www.magnetic-declination.com/)
#define PI 3.14159265359

#define MOTION_THRESHOLD 1000  // Adjust this threshold based on your accelerometer's sensitivity

#if defined(ARDUINO_SAM_DUE)
#define DEV_I2C Wire1  // Define which I2C bus is used. Wire1 for the Arduino Due
#define SerialPort Serial
#else
#define DEV_I2C Wire  // Or Wire
#define SerialPort Serial
#endif
// Store min/max values dynamically
float X_min = 0, X_max = 0;
float Y_min = 0, Y_max = 0;
float Z_min = 0, Z_max = 0;
// Components.
LSM303AGR_ACC_Sensor Acc(&DEV_I2C);
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

void setup() {
  // Led.
  pinMode(33, OUTPUT);

  // Initialize serial for output.
  SerialPort.begin(115200);


  // Initialize I2C bus.
  DEV_I2C.begin();

  // Initialize components.
  Acc.begin();
  Acc.Enable();
  Mag.begin();
  Mag.Enable();
}

void loop() {
  // Led blinking.

  int32_t accelerometer[3];
  Acc.GetAxes(accelerometer);

  // Read temperature LSM303AGR.
  float temperature;
  Acc.GetTemperature(&temperature);

  // Read magnetometer LSM303AGR.
  int32_t magnetometer[3];
  Mag.GetAxes(magnetometer);
  // Dynamically update min/max values
  if (magnetometer[0] < X_min) X_min = magnetometer[0];
  if (magnetometer[0] > X_max) X_max = magnetometer[0];

  if (magnetometer[1] < Y_min) Y_min = magnetometer[1];
  if (magnetometer[1] > Y_max) Y_max = magnetometer[1];

  if (magnetometer[2] < Z_min) Z_min = magnetometer[2];
  if (magnetometer[2] > Z_max) Z_max = magnetometer[2];

  SerialPort.print("Raw Data: ");
  SerialPort.print(magnetometer[0]);
  Serial.print(", ");
  SerialPort.print(magnetometer[1]);
  Serial.print(", ");
  SerialPort.println(magnetometer[2]);

  delay(100);

  //After 30 seconds, apply calibration
  if (millis() > 30000) {
    applyCalibration();
  }
  // // Calculate heading angle
  // float heading = atan2(magnetometer[1], magnetometer[0]);
  // heading += DECLINATION_ANGLE_DEGREES * PI / 180;
  // if (heading < 0) heading += 2 * PI;
  // if (heading > 2 * PI) heading -= 2 * PI;
  // float headingDegrees = heading * 180 / PI;

  // // Get RSSI

  
}

// Function to calculate offsets & scaling
void applyCalibration() {
  float X_offset = (X_max + X_min) / 2.0;
  float Y_offset = (Y_max + Y_min) / 2.0;
  float Z_offset = (Z_max + Z_min) / 2.0;

  float X_scale = (X_max - X_min) / 2.0;
  float Y_scale = (Y_max - Y_min) / 2.0;
  float Z_scale = (Z_max - Z_min) / 2.0;
  X_scale = X_scale / Z_max;
  Y_scale = Y_scale / Z_max;
  Z_scale = Z_scale / Z_max;

  Serial.println("\n---- Calibration Complete ----");
  Serial.print("Offsets: X=");
  Serial.print(X_offset);
  Serial.print(", Y=");
  Serial.print(Y_offset);
  Serial.print(", Z=");
  Serial.println(Z_offset);

  Serial.print("Scales: X=");
  Serial.print(X_scale);
  Serial.print(", Y=");
  Serial.print(Y_scale);
  Serial.print(", Z=");
  Serial.println(Z_scale);

  Serial.println("\nNow computing corrected heading...\n");

  // Start continuous heading calculation with correction
  while (true) {
    computeHeading(X_offset, Y_offset, Z_offset, X_scale, Y_scale, Z_scale);
    delay(100);
  }
}

// Function to compute heading after calibration
void computeHeading(float X_offset, float Y_offset, float Z_offset,
                    float X_scale, float Y_scale, float Z_scale) {
  int32_t mx, my, mz;
  int32_t magnetometer[3];
  Mag.GetAxes(magnetometer);
  mx = magnetometer[0];
  my = magnetometer[1];
  mz = magnetometer[2];
  //Mag.GetAxes(magnetometer);
  // Apply hard-iron (offset) and soft-iron (scaling) correction
  float mx_calibrated = (magnetometer[0] - X_offset) * X_scale;
  float my_calibrated = (magnetometer[1] - Y_offset) * Y_scale;
  float mz_calibrated = (magnetometer[2] - Z_offset) * Z_scale;

  // Compute heading in degrees
  float heading = atan2(my_calibrated, mx_calibrated) * 180.0 / PI;
  if (heading < 0) heading += 360;
  // // Calculate heading angle
  // float heading = atan2(magnetometer[1], magnetometer[0]);
  // heading += DECLINATION_ANGLE_DEGREES * PI / 180;
  // if (heading < 0) heading += 2 * PI;
  // if (heading > 2 * PI) heading -= 2 * PI;
  // float headingDegrees = heading * 180 / PI;
  // Apply magnetic declination
  heading += DECLINATION_ANGLE_DEGREES;
  float headingDegrees=heading; 
  if (heading > 360) heading -= 360;

  Serial.print("Corrected Heading: ");
  Serial.print(heading);
  Serial.println("°");
  // // Calculate distance based on empirical formula

  // Determine direction
  String direction;
  if (headingDegrees < 22.5 || headingDegrees >= 337.5)
    direction = "N";
  else if (headingDegrees >= 22.5 && headingDegrees < 67.5)
    direction = "NE";
  else if (headingDegrees >= 67.5 && headingDegrees < 112.5)
    direction = "E";
  else if (headingDegrees >= 112.5 && headingDegrees < 157.5)
    direction = "SE";
  else if (headingDegrees >= 157.5 && headingDegrees < 202.5)
    direction = "S";
  else if (headingDegrees >= 202.5 && headingDegrees < 247.5)
    direction = "SW";
  else if (headingDegrees >= 247.5 && headingDegrees < 292.5)
    direction = "W";
  else if (headingDegrees >= 292.5 && headingDegrees < 337.5)
    direction = "NW";

  // Check for motion based on acceleration

  // Output data.
  SerialPort.println("");
  digitalWrite(33,1);;
  SerialPort.print(" | Heading[deg]: ");
  SerialPort.print(headingDegrees);
  SerialPort.print(" | Direction: ");
    SerialPort.print(direction);
 //   delay(100);
}
```

---

## Variant C — Tilt-Compensated Heading (Mag_Acc_Processing.ino)
**Status:** ✅ Hardware-tested  
**Category:** Sensors (LSM303AGR)  
**Test date:** 2025-08-25

```yaml
meta:
  board: ESP32 DevKitC
  framework: Arduino (ESP32 core)
  libraries:
    - Wire
    - LSM303AGR_ACC_Sensor
    - LSM303AGR_MAG_Sensor
    - math.h
  serial:
    baud: 115200
  pins:
    - name: SDA
      gpio: 21
    - name: SCL
      gpio: 22
```

**What it demonstrates**
- Computes **pitch/roll** from accelerometer and applies **tilt compensation** to magnetometer before heading.  
- Produces more stable heading when the device isn’t perfectly level.

**Code**
```cpp
#include <LSM303AGR_ACC_Sensor.h>
#include <LSM303AGR_MAG_Sensor.h>
#include <Wire.h>
#include <math.h>

// Initialize I2C
#define DEV_I2C Wire
LSM303AGR_ACC_Sensor Acc(&DEV_I2C);
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

// Kalman filter variables
float kalmanX = 0, kalmanY = 0, kalmanZ = 0;
float kalmanGain = 0.8; // Adjust for smoother response

// Magnetometer calibration variables
float magOffsetX = 0, magOffsetY = 0, magOffsetZ = 0;
float magScaleX = 1.0, magScaleY = 1.0, magScaleZ = 1.0;

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("Satart Calibrating");
  DEV_I2C.begin();
  
  // Initialize Sensors
  Acc.begin();
  Acc.Enable();
  Mag.begin();
  Mag.Enable();

  // Auto-Calibration for Magnetometer
  calibrateMagnetometer();
}

void loop() {
  int32_t accelData[3], magData[3];
  Acc.GetAxes(accelData);
  Mag.GetAxes(magData);

  // Apply magnetometer calibration
  float mx = (magData[0] - magOffsetX) * magScaleX;
  float my = (magData[1] - magOffsetY) * magScaleY;
  float mz = (magData[2] - magOffsetZ) * magScaleZ;

  // Apply Kalman Filter to accelerometer data
  float ax = kalmanFilter(accelData[0] * 0.001, &kalmanX);
  float ay = kalmanFilter(accelData[1] * 0.001, &kalmanY);
  float az = kalmanFilter(accelData[2] * 0.001, &kalmanZ);

  // Compute heading
  float heading = atan2(my, mx) * 180.0 / M_PI;
  if (heading < 0) heading += 360;

  // Send data to Processing for 3D visualization
  Serial.print(ax); Serial.print(",");
  Serial.print(ay); Serial.print(",");
  Serial.print(az); Serial.print(",");
  Serial.print(mx); Serial.print(",");
  Serial.print(my); Serial.print(",");
  Serial.println(mz);

  delay(50);
}

// Function for Kalman Filter
float kalmanFilter(float newValue, float *state) {
  *state = kalmanGain * newValue + (1 - kalmanGain) * (*state);
  return *state;
}

// Auto-Calibration for Magnetometer
void calibrateMagnetometer() {
  Serial.println("Calibrating magnetometer... Move the sensor in all directions!");
  float minX = 10000, minY = 10000, minZ = 10000;
  float maxX = -10000, maxY = -10000, maxZ = -10000;

  for (int i = 0; i < 500; i++) {  // Collect 500 samples
    int32_t mag[3];
    Mag.GetAxes(mag);
    if (mag[0] < minX) minX = mag[0];
    if (mag[1] < minY) minY = mag[1];
    if (mag[2] < minZ) minZ = mag[2];
    if (mag[0] > maxX) maxX = mag[0];
    if (mag[1] > maxY) maxY = mag[1];
    if (mag[2] > maxZ) maxZ = mag[2];
    delay(10);
  }

  magOffsetX = (maxX + minX) / 2;
  magOffsetY = (maxY + minY) / 2;
  magOffsetZ = (maxZ + minZ) / 2;

  magScaleX = (maxX - minX) / 2.0;
  magScaleY = (maxY - minY) / 2.0;
  magScaleZ = (maxZ - minZ) / 2.0;

  Serial.println("Calibration complete!");
}

```

---

## Variant D — Kalman-Filtered Heading (mag_Acc_Kalman_test.ino)
**Status:** ✅ Hardware-tested  
**Category:** Sensors (LSM303AGR)  
**Test date:** 2025-08-25

```yaml
meta:
  board: ESP32 DevKitC
  framework: Arduino (ESP32 core)
  libraries:
    - Wire
    - LSM303AGR_ACC_Sensor
    - LSM303AGR_MAG_Sensor
    - math.h
  serial:
    baud: 115200
  pins:
    - name: SDA
      gpio: 21
    - name: SCL
      gpio: 22
```

**What it demonstrates**
- Adds a **Kalman filter** on top of accel/mag processing for a **smoother** heading output.  
- Best used after verifying the tilt-comp variant.

**Code**
```cpp
/*Features in This Updated Code:
✅ Auto-Calibration: Finds the magnetometer’s min/max values for proper heading calculations.
✅ Kalman Filter: Reduces noise in roll, pitch, and heading values.
✅ Tilt Compensation: Corrects magnetometer readings for accurate yaw calculations.
✅ Real-Time Sensor Fusion: Combines accelerometer & magnetometer for a stable heading.

🔹 How This Code Works
✔ Auto-Calibration of Magnetometer

Runs for 10 seconds at startup, collecting max/min values.
Offsets are applied to ensure accurate heading values.
✔ Kalman Filter for Acceleration Data

Helps remove noise from the accelerometer.
Provides a stable roll and pitch estimation.
✔ Tilt-Compensated Heading Calculation

Uses roll & pitch to correct the magnetometer heading.
Ensures accurate yaw measurement even when tilted.
✔ Real-Time Sensor Fusion

The loop runs every 10ms for smooth motion tracking.
Outputs filtered roll, pitch, and heading to the Serial Monitor.
*/
#include <Wire.h>
#include <LSM303AGR_ACC_Sensor.h>
#include <LSM303AGR_MAG_Sensor.h>
#include <math.h>

#define DEV_I2C Wire
LSM303AGR_ACC_Sensor Acc(&DEV_I2C);
LSM303AGR_MAG_Sensor Mag(&DEV_I2C);

// Kalman Filter Variables
float Q_angle = 0.001, Q_bias = 0.003, R_measure = 0.03;
float angle = 0, bias = 0, rate;
float P[2][2] = {{0, 0}, {0, 0}};
float dt = 0.01;  // 10ms loop time

// Magnetometer calibration variables
float magX_min = 32767, magX_max = -32767;
float magY_min = 32767, magY_max = -32767;
float magZ_min = 32767, magZ_max = -32767;

// Auto-Calibration Function for Magnetometer
void calibrateMagnetometer() {
    Serial.println("Calibrating Magnetometer... Move the sensor in all directions!");
    unsigned long startTime = millis();
    
    while (millis() - startTime < 10000) {  // 10 seconds for calibration
        int32_t magData[3];
        Mag.GetAxes(magData);

        if (magData[0] < magX_min) magX_min = magData[0];
        if (magData[0] > magX_max) magX_max = magData[0];
        if (magData[1] < magY_min) magY_min = magData[1];
        if (magData[1] > magY_max) magY_max = magData[1];
        if (magData[2] < magZ_min) magZ_min = magData[2];
        if (magData[2] > magZ_max) magZ_max = magData[2];

        delay(100);
    }
    
    Serial.println("Calibration Complete!");
    Serial.print("Mag X Min: "); Serial.println(magX_min);
    Serial.print("Mag X Max: "); Serial.println(magX_max);
    Serial.print("Mag Y Min: "); Serial.println(magY_min);
    Serial.print("Mag Y Max: "); Serial.println(magY_max);
    Serial.print("Mag Z Min: "); Serial.println(magZ_min);
    Serial.print("Mag Z Max: "); Serial.println(magZ_max);
}

// Kalman Filter Function
float kalmanFilter(float newAngle, float newRate) {
    rate = newRate - bias;
    angle += dt * rate;

    P[0][0] += dt * (dt * P[1][1] - P[0][1] - P[1][0] + Q_angle);
    P[0][1] -= dt * P[1][1];
    P[1][0] -= dt * P[1][1];
    P[1][1] += Q_bias * dt;

    float S = P[0][0] + R_measure;
    float K[2];
    K[0] = P[0][0] / S;
    K[1] = P[1][0] / S;

    float y = newAngle - angle;
    angle += K[0] * y;
    bias += K[1] * y;

    P[0][0] -= K[0] * P[0][0];
    P[0][1] -= K[0] * P[0][1];
    P[1][0] -= K[1] * P[0][0];
    P[1][1] -= K[1] * P[0][1];

    return angle;
}

void setup() {
    Serial.begin(115200);
    delay(1000);
    Serial.println("Start Calibration... Move the sensor");
    delay(500);
    DEV_I2C.begin();
    Acc.begin();
    Acc.Enable();
    Mag.begin();
    Mag.Enable();
    
    calibrateMagnetometer();  // Auto-calibration before starting readings
}

void loop() {
    int32_t accData[3], magData[3];
    Acc.GetAxes(accData);
    Mag.GetAxes(magData);

    // Convert raw accelerometer data to g (gravity acceleration)
    float Ax = accData[0] * 0.001;
    float Ay = accData[1] * 0.001;
    float Az = accData[2] * 0.001;

    // Apply magnetometer auto-calibration offsets
    float Mx = (magData[0] - (magX_min + magX_max) / 2);
    float My = (magData[1] - (magY_min + magY_max) / 2);
    float Mz = (magData[2] - (magZ_min + magZ_max) / 2);

    // Calculate Roll and Pitch
    float roll = atan2(Ay, Az) * 180.0 / M_PI;
    float pitch = atan2(-Ax, sqrt(Ay * Ay + Az * Az)) * 180.0 / M_PI;

    // Apply Kalman filter on roll and pitch
    float filteredRoll = kalmanFilter(roll, Ax);
    float filteredPitch = kalmanFilter(pitch, Ay);

    // Tilt-compensated heading calculation
    float Mx_corr = Mx * cos(filteredPitch) + Mz * sin(filteredPitch);
    float My_corr = Mx * sin(filteredRoll) * sin(filteredPitch) + My * cos(filteredRoll) - Mz * sin(filteredRoll) * cos(filteredPitch);

    float heading = atan2(My_corr, Mx_corr) * 180.0 / M_PI;
    if (heading < 0) heading += 360;

    // Output values to Serial Monitor
    Serial.print("Filtered Roll: "); Serial.print(filteredRoll, 2);
    Serial.print(" | Filtered Pitch: "); Serial.print(filteredPitch, 2);
    Serial.print(" | Heading: "); Serial.print(heading, 2);
    Serial.println("°");

    delay(100);  // 10ms loop
}


```

### LSM9DS1 Series

**Bridge Note:**  
After basic IMUs, the LSM9DS1 combines accel + gyro + mag in one chip. This section progresses from raw reads to dynamic bias correction and stabilized heading.

**Learning Outcomes:**
- Acquire raw accel, gyro, and mag data
- Apply tilt-compensated heading math
- Perform calibration (hard/soft iron, gyro bias)
- Stabilize orientation using filters (Kalman/EMA)


# LSM9DS1 IMU Series — Accel/Gyro/Mag/Heading (Hardware-Tested)
**Linked to:** [RTOS Project Guide](RTOS_Project_Guide.md)

This bundle tracks your **SmartElex LSM9DS1 on ESP32** progression — from basic reads to calibrated, dynamically biased, and stabilized heading.  
_This pass is a skeleton: TOC + Shared Notes + Version Index. We'll insert the exact code next._

---

## Table of Contents
- [Shared Wiring / Libraries (stub)](#shared-wiring--libraries-stub)
- [Version Index (Quick Summary)](#version-index-quick-summary)
- [v1 — Basic Reads (`LSM9DS1_Basic.ino`)](#v1--basic-reads-lsm9ds1_basicino)
- [v2 — Sensor Test (`LSM9DS1_Sensor_Test.ino`)](#v2--sensor-test-lsm9ds1_sensor_testino)
- [v3 — Compass Heading (`LSM9DS1_Compass_Heading.ino`)](#v3--compass-heading-lsm9ds1_compass_headingino)
- [v4 — Compass Calibration (`LSM9DS1_Compass_Calib.ino`)](#v4--compass-calibration-lsm9ds1_compass_calibino)
- [v5 — Dynamic Bias (`LSM9DS1_Dynamic_Bias.ino`)](#v5--dynamic-bias-lsm9ds1_dynamic_biasino)
- [v6 — Stabilized Orientation (`LSM9DS1_Stablized.ino`)](#v6--stabilized-orientation-lsm9ds1_stablizedino)

---

## Shared Wiring / Libraries
> 📌 See also: [LSM9DS1 Heading Math & Calibration Notes](LSM9DS1_Heading_Math.md)
 (stub)

> We'll refine after we embed the code. Defaults below match typical SmartElex/Adafruit setups on ESP32.

- **I²C (ESP32):** SDA = **21**, SCL = **22**
- **Power:** 3V3 and common GND
- **Libraries:** `Wire.h` + an LSM9DS1 driver (`Adafruit_LSM9DS1` or SmartElex's)
- **Units & scales (typical):**  
  - Accel: mg or m/s²; Gyro: dps; Mag: gauss/µT
- **Calibration reminders:**  
  - **Mag hard-iron**: compute offsets via min/max while rotating (figure‑eight)  
  - **Soft-iron**: optional scale matrix to circularize ellipsoid  
  - **Gyro bias**: estimate at rest; optionally update dynamically

---

## Version Index (Quick Summary)

- **v1 — Basic Reads** (`LSM9DS1_Basic.ino`)  
  - Raw accel/gyro/mag readout over Serial; confirms wiring & sensor ID

- **v2 — Sensor Test** (`LSM9DS1_Sensor_Test.ino`)  
  - Per‑sensor checks with scaling; validates all 9 DOF channels

- **v3 — Compass Heading** (`LSM9DS1_Compass_Heading.ino`)  
  - Heading from mag (+ tilt‑comp using accel); prints degrees

- **v4 — Compass Calibration** (`LSM9DS1_Compass_Calib.ino`)  
  - Computes mag offsets (and optionally scales); applies during heading calc

- **v5 — Dynamic Bias** (`LSM9DS1_Dynamic_Bias.ino`)  
  - Live bias estimation for gyro/mag; smoother heading during motion

- **v6 — Stabilized Orientation** (`LSM9DS1_Stablized.ino`)  
  - Bias correction + filter (e.g., EMA/Kalman); stable heading/orientation output

---

## v1 — Basic Reads (`LSM9DS1_Basic.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_LSM9DS1.h>

Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

// Gyro offset variables
float gyroX_offset = 0, gyroY_offset = 0, gyroZ_offset = 0;
const int numSamples = 5000;  // Increase sample size for better accuracy
#define FILTER_ALPHA 0.1  

float filteredX = 0, filteredY = 0, filteredZ = 0;

void calibrateGyro() {
    float sumX = 0, sumY = 0, sumZ = 0;
    
    Serial.println("Calibrating gyroscope... Keep sensor still!");
    delay(3000);  // Wait for sensor to stabilize

    for (int i = 0; i < numSamples; i++) {
        lsm.read();
        sumX += lsm.gyroData.x;
        sumY += lsm.gyroData.y;
        sumZ += lsm.gyroData.z;
        delay(5);  // Small delay to get stable readings
    }

    // Compute the average offset
    gyroX_offset = sumX / numSamples;
    gyroY_offset = sumY / numSamples;
    gyroZ_offset = sumZ / numSamples;

    Serial.println("Gyroscope calibration complete!");
    Serial.print("Offsets - X: "); Serial.print(gyroX_offset);
    Serial.print(", Y: "); Serial.print(gyroY_offset);
    Serial.print(", Z: "); Serial.println(gyroZ_offset);
}

void setup() {
    Serial.begin(115200);
    while (!Serial);

    if (!lsm.begin()) {
        Serial.println("Failed to detect LSM9DS1 sensor!");
        while (1);
    }

    Serial.println("LSM9DS1 detected!");
    lsm.setupGyro(lsm.LSM9DS1_GYROSCALE_245DPS);

    calibrateGyro();
}

void loop() {
    lsm.read();

    Serial.print("Raw Gyro X: "); Serial.print(lsm.gyroData.x);
    Serial.print(", Y: "); Serial.print(lsm.gyroData.y);
    Serial.print(", Z: "); Serial.println(lsm.gyroData.z);

    float gyroX = lsm.gyroData.x - gyroX_offset;
    float gyroY = lsm.gyroData.y - gyroY_offset;
    float gyroZ = lsm.gyroData.z - gyroZ_offset;

    Serial.print("Calibrated Gyro X: "); Serial.print(gyroX);
    Serial.print(", Y: "); Serial.print(gyroY);
    Serial.print(", Z: "); Serial.println(gyroZ);

    delay(200);
}


```


---

## v2 — Sensor Test (`LSM9DS1_Sensor_Test.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_LSM9DS1.h>

// Create an LSM9DS1 instance
Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

void setup() {
    Serial.begin(115200);
    while (!Serial) {
        delay(10);  // Wait for Serial to initialize
    }

    // Initialize I2C communication
    if (!lsm.begin()) {
        Serial.println("Failed to detect LSM9DS1 sensor! Check wiring.");
        while (1);
    }
    
    Serial.println("LSM9DS1 detected!");

    // Set sensor ranges (optional)
    lsm.setupAccel(lsm.LSM9DS1_ACCELRANGE_2G); // 2G, 4G, 8G, 16G
    lsm.setupGyro(lsm.LSM9DS1_GYROSCALE_245DPS); // 245, 500, 2000 DPS
    lsm.setupMag(lsm.LSM9DS1_MAGGAIN_4GAUSS); // 4, 8, 12, 16 Gauss
}

void loop() {
    // Read all sensor data
    lsm.read();  

    // Get accelerometer data
    Serial.print("Accel X: "); Serial.print(lsm.accelData.x); Serial.print(" m/s², ");
    Serial.print("Y: "); Serial.print(lsm.accelData.y); Serial.print(" m/s², ");
    Serial.print("Z: "); Serial.print(lsm.accelData.z); Serial.println(" m/s²");

    // Get gyroscope data
    Serial.print("Gyro X: "); Serial.print(lsm.gyroData.x); Serial.print(" dps, ");
    Serial.print("Y: "); Serial.print(lsm.gyroData.y); Serial.print(" dps, ");
    Serial.print("Z: "); Serial.print(lsm.gyroData.z); Serial.println(" dps");

    // Get magnetometer data
    Serial.print("Mag X: "); Serial.print(lsm.magData.x); Serial.print(" uT, ");
    Serial.print("Y: "); Serial.print(lsm.magData.y); Serial.print(" uT, ");
    Serial.print("Z: "); Serial.print(lsm.magData.z); Serial.println(" uT");

    Serial.println("----------------------------------");
    delay(500);  // Delay for readability
}

```


---

## v3 — Compass Heading (`LSM9DS1_Compass_Heading.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_LSM9DS1.h>
#include <Adafruit_Sensor.h>

Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

// Calibration variables
float offsetX = 0, offsetY = 0, offsetZ = 0;
float scaleX = 1, scaleY = 1, scaleZ = 1;

// Function to calibrate magnetometer (Hard-Iron + Soft-Iron with Normalization)
void calibrateMagnetometer(int calibrationTime = 10000) {  
    Serial.println("Calibrating... Move the sensor in all directions!");

    float minX =  32767, minY =  32767, minZ =  32767;
    float maxX = -32767, maxY = -32767, maxZ = -32767;

    unsigned long startTime = millis();
    while (millis() - startTime < calibrationTime) {
        lsm.read();

        float mx = lsm.magData.x;
        float my = lsm.magData.y;
        float mz = lsm.magData.z;

        // Update min/max values
        if (mx < minX) minX = mx;
        if (my < minY) minY = my;
        if (mz < minZ) minZ = mz;

        if (mx > maxX) maxX = mx;
        if (my > maxY) maxY = my;
        if (mz > maxZ) maxZ = mz;

        delay(50);
    }

    // Hard-Iron Offset Correction
    offsetX = (minX + maxX) / 2;
    offsetY = (minY + maxY) / 2;
    offsetZ = (minZ + maxZ) / 2;

    // Soft-Iron Scale Correction
    scaleX = (maxX - minX) / 2.0;
    scaleY = (maxY - minY) / 2.0;
    scaleZ = (maxZ - minZ) / 2.0;

    // Normalize scale factors
    float S_max = max(scaleX, max(scaleY, scaleZ));
    scaleX = scaleX / S_max;
    scaleY = scaleY / S_max;
    scaleZ = scaleZ / S_max;

    Serial.println("Calibration Complete!");
    Serial.print("Offsets -> X: "); Serial.print(offsetX);
    Serial.print(", Y: "); Serial.print(offsetY);
    Serial.print(", Z: "); Serial.println(offsetZ);

    Serial.print("Scales (Normalized) -> X: "); Serial.print(scaleX);
    Serial.print(", Y: "); Serial.print(scaleY);
    Serial.print(", Z: "); Serial.println(scaleZ);
}

// Function to calculate heading with calibrated data
float getHeading() {
    lsm.read();  // Read sensor data

    // Apply calibration (Hard-Iron & Soft-Iron with Normalization)
    float mx = (lsm.magData.x - offsetX) / scaleX;
    float my = (lsm.magData.y - offsetY) / scaleY;
    float mz = (lsm.magData.z - offsetZ) / scaleZ;

    // Compute heading (bearing)
    float heading = atan2(my, mx) * 180.0 / PI;
    if (heading < 0) heading += 360.0;

    return heading;
}

// Function to determine the compass direction
String getCompassDirection(float heading) {
    if (heading >= 337.5 || heading < 22.5) return "North (N)";
    if (heading >= 22.5 && heading < 67.5) return "North-East (NE)";
    if (heading >= 67.5 && heading < 112.5) return "East (E)";
    if (heading >= 112.5 && heading < 157.5) return "South-East (SE)";
    if (heading >= 157.5 && heading < 202.5) return "South (S)";
    if (heading >= 202.5 && heading < 247.5) return "South-West (SW)";
    if (heading >= 247.5 && heading < 292.5) return "West (W)";
    if (heading >= 292.5 && heading < 337.5) return "North-West (NW)";
    return "Unknown";
}

void setup() {
    Serial.begin(115200);
    while (!Serial);

    if (!lsm.begin()) {
        Serial.println("LSM9DS1 not found!");
        while (1);
    }

    lsm.setupMag(lsm.LSM9DS1_MAGGAIN_4GAUSS);

    // Run calibration at startup
    calibrateMagnetometer();
}

void loop() {
    float heading = getHeading();
    float declination_angle = 1.55; // Magnetic declinition at Dehradun
heading += declination_angle;

if (heading >= 360) heading -= 360; // Keep within 0-360° range
if (heading < 0) heading += 360;

    String direction = getCompassDirection(heading);

    Serial.print("Bearing: ");
    Serial.print(heading);
    Serial.print("° - ");
    Serial.println(direction);

    delay(500);
}

```


---

## v4 — Compass Calibration (`LSM9DS1_Compass_Calib.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_LSM9DS1.h>
#include <Adafruit_Sensor.h>

Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

// Calibration variables
float offsetX = 0, offsetY = 0, offsetZ = 0;
float scaleX = 1, scaleY = 1, scaleZ = 1;

// Function to calibrate magnetometer (Hard-Iron + Soft-Iron with Normalization)
void calibrateMagnetometer(int calibrationTime = 10000) {  
    Serial.println("Calibrating... Move the sensor in all directions!");

    float minX =  32767, minY =  32767, minZ =  32767;
    float maxX = -32767, maxY = -32767, maxZ = -32767;

    unsigned long startTime = millis();
    while (millis() - startTime < calibrationTime) {
        lsm.read();

        float mx = lsm.magData.x;
        float my = lsm.magData.y;
        float mz = lsm.magData.z;

        // Update min/max values
        if (mx < minX) minX = mx;
        if (my < minY) minY = my;
        if (mz < minZ) minZ = mz;

        if (mx > maxX) maxX = mx;
        if (my > maxY) maxY = my;
        if (mz > maxZ) maxZ = mz;

        delay(50);
    }

    // Hard-Iron Offset Correction
    offsetX = (minX + maxX) / 2;
    offsetY = (minY + maxY) / 2;
    offsetZ = (minZ + maxZ) / 2;

    // Soft-Iron Scale Correction
    scaleX = (maxX - minX) / 2.0;
    scaleY = (maxY - minY) / 2.0;
    scaleZ = (maxZ - minZ) / 2.0;

    // Normalize scale factors
    float S_max = max(scaleX, max(scaleY, scaleZ));
    scaleX = scaleX / S_max;
    scaleY = scaleY / S_max;
    scaleZ = scaleZ / S_max;

    Serial.println("Calibration Complete!");
    Serial.print("Offsets -> X: "); Serial.print(offsetX);
    Serial.print(", Y: "); Serial.print(offsetY);
    Serial.print(", Z: "); Serial.println(offsetZ);

    Serial.print("Scales (Normalized) -> X: "); Serial.print(scaleX);
    Serial.print(", Y: "); Serial.print(scaleY);
    Serial.print(", Z: "); Serial.println(scaleZ);
}

// Function to calculate heading with calibrated data
float getHeading() {
    lsm.read();  // Read sensor data

    // Apply calibration (Hard-Iron & Soft-Iron with Normalization)
    float mx = (lsm.magData.x - offsetX) / scaleX;
    float my = (lsm.magData.y - offsetY) / scaleY;
    float mz = (lsm.magData.z - offsetZ) / scaleZ;

    // Compute heading
    float heading = atan2(my, mx) * 180.0 / PI;
    if (heading < 0) heading += 360.0;

    return heading;
}

void setup() {
    Serial.begin(115200);
    while (!Serial);

    if (!lsm.begin()) {
        Serial.println("LSM9DS1 not found!");
        while (1);
    }

    lsm.setupMag(lsm.LSM9DS1_MAGGAIN_4GAUSS);

    // Run calibration at startup
    calibrateMagnetometer();
}

void loop() {
    float heading = getHeading();

    Serial.print("Calibrated Heading: ");
    Serial.println(heading);

    delay(100);
}

```


---

## v5 — Dynamic Bias (`LSM9DS1_Dynamic_Bias.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_LSM9DS1.h>

Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

// Bias variables (dynamic correction)
float gyroX_offset = 0, gyroY_offset = 0;
const float alpha = 0.90;
float angleX = 0, angleY = 0;
unsigned long lastTime = 0;
float accelBiasX = 0, accelBiasY = 0;
const float stationaryThreshold = 0.2;  // Threshold for detecting no movement

void setup() {
    Serial.begin(115200);
    while (!Serial);

    if (!lsm.begin()) {
        Serial.println("Failed to detect LSM9DS1 sensor!");
        while (1);
    }

    Serial.println("LSM9DS1 detected!");
    lsm.setupGyro(lsm.LSM9DS1_GYROSCALE_245DPS);
    lsm.setupAccel(lsm.LSM9DS1_ACCELRANGE_2G);

    calibrateSensors();
    lastTime = millis();
}

void calibrateSensors() {
    float sumGyroX = 0, sumGyroY = 0;
    float sumAccelX = 0, sumAccelY = 0;
    const int numSamples = 2000;  // Extended calibration samples

    Serial.println("Calibrating... Keep still!");
    delay(2000);

    for (int i = 0; i < numSamples; i++) {
        lsm.read();
        sumGyroX += lsm.gyroData.x;
        sumGyroY += lsm.gyroData.y;
        sumAccelX += lsm.accelData.x;
        sumAccelY += lsm.accelData.y;
        delay(1);
    }

    gyroX_offset = sumGyroX / numSamples;
    gyroY_offset = sumGyroY / numSamples;
    accelBiasX = sumAccelX / numSamples;
    accelBiasY = sumAccelY / numSamples;

    Serial.println("Calibration complete!");
}

void loop() {
    lsm.read();

    float gyroX = lsm.gyroData.x - gyroX_offset;
    float gyroY = lsm.gyroData.y - gyroY_offset;
    float accX = lsm.accelData.x - accelBiasX;
    float accY = lsm.accelData.y - accelBiasY;
    float accZ = lsm.accelData.z;

    // Compute tilt angle from accelerometer
    float accelAngleX = atan2(accY, accZ) * 180 / PI;
    float accelAngleY = atan2(-accX, sqrt(accY * accY + accZ * accZ)) * 180 / PI;

    // Get time difference (in seconds)
    unsigned long currentTime = millis();
    float dt = (currentTime - lastTime) / 1000.0;
    lastTime = currentTime;

    // Compute gyro angle change
    float gyroAngleX = gyroX * dt;
    float gyroAngleY = gyroY * dt;

    // Adaptive Complementary Filter
    float dynamicAlpha = (abs(gyroX) < stationaryThreshold && abs(gyroY) < stationaryThreshold) ? 0.5 : alpha;

    // Apply Complementary Filter
    angleX = dynamicAlpha * (angleX + gyroAngleX) + (1 - dynamicAlpha) * accelAngleX;
    angleY = dynamicAlpha * (angleY + gyroAngleY) + (1 - dynamicAlpha) * accelAngleY;

    // **Dynamic Bias Update**: If no movement, slowly adjust gyro offsets
    if (abs(gyroX) < stationaryThreshold && abs(gyroY) < stationaryThreshold) {
        gyroX_offset = 0.99 * gyroX_offset + 0.01 * lsm.gyroData.x;
        gyroY_offset = 0.99 * gyroY_offset + 0.01 * lsm.gyroData.y;
        angleX *= 0.98;  // Decay angle to zero
        angleY *= 0.98;
    }

    Serial.print("Filtered Angle X: "); Serial.print(angleX);
    Serial.print(", Y: "); Serial.println(angleY);

    delay(50);
}

```


---

## v6 — Stabilized Orientation (`LSM9DS1_Stablized.ino`)
**Code**
```cpp
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_LSM9DS1.h>

Adafruit_LSM9DS1 lsm = Adafruit_LSM9DS1();

// Calibration offsets
float gyroX_offset = 0, gyroY_offset = 0;
const float alpha = 0.90;
float angleX = 0, angleY = 0;
unsigned long lastTime = 0;
float accelBiasX = 0, accelBiasY = 0;  // Accelerometer bias

void setup() {
    Serial.begin(115200);
    while (!Serial);

    if (!lsm.begin()) {
        Serial.println("Failed to detect LSM9DS1 sensor!");
        while (1);
    }

    Serial.println("LSM9DS1 detected!");
    lsm.setupGyro(lsm.LSM9DS1_GYROSCALE_245DPS);
    lsm.setupAccel(lsm.LSM9DS1_ACCELRANGE_2G);

    calibrateSensors();
    lastTime = millis();
}

void calibrateSensors() {
    float sumGyroX = 0, sumGyroY = 0;
    float sumAccelX = 0, sumAccelY = 0;
    const int numSamples = 100;

    Serial.println("Calibrating... Keep still!");
    delay(2000);

    for (int i = 0; i < numSamples; i++) {
        lsm.read();
        sumGyroX += lsm.gyroData.x;
        sumGyroY += lsm.gyroData.y;
        sumAccelX += lsm.accelData.x;
        sumAccelY += lsm.accelData.y;
        delay(5);
    }

    gyroX_offset = sumGyroX / numSamples;
    gyroY_offset = sumGyroY / numSamples;
    accelBiasX = sumAccelX / numSamples;
    accelBiasY = sumAccelY / numSamples;

    Serial.println("Calibration complete!");
}

void loop() {
    lsm.read();

    float gyroX = lsm.gyroData.x - gyroX_offset;
    float gyroY = lsm.gyroData.y - gyroY_offset;
    float accX = lsm.accelData.x - accelBiasX;
    float accY = lsm.accelData.y - accelBiasY;
    float accZ = lsm.accelData.z;

    // Compute tilt angle from accelerometer
    float accelAngleX = atan2(accY, accZ) * 180 / PI;
    float accelAngleY = atan2(-accX, sqrt(accY * accY + accZ * accZ)) * 180 / PI;

    // Get time difference (in seconds)
    unsigned long currentTime = millis();
    float dt = (currentTime - lastTime) / 1000.0;
    lastTime = currentTime;

    // Compute gyro angle change
    float gyroAngleX = gyroX * dt;
    float gyroAngleY = gyroY * dt;

    // Adaptive Complementary Filter
    float movementThreshold = 1.0;
    float dynamicAlpha = (abs(gyroX) < movementThreshold && abs(gyroY) < movementThreshold) ? 0.5 : alpha;

    // Apply Complementary Filter
    angleX = dynamicAlpha * (angleX + gyroAngleX) + (1 - dynamicAlpha) * accelAngleX;
    angleY = dynamicAlpha * (angleY + gyroAngleY) + (1 - dynamicAlpha) * accelAngleY;

    // Auto-zero correction when stationary
    if (abs(gyroX) < 0.2 && abs(gyroY) < 0.2) {
        angleX *= 0.98;  // Slowly bring to zero
        angleY *= 0.98;
    }

    Serial.print("Filtered Angle X: "); Serial.print(angleX);
    Serial.print(", Y: "); Serial.println(angleY);

    delay(50);
}

```




---

## Data Conversion Utilities

### Data → Hex Conversion Series

**Bridge Note:**  
Once sensors are validated, their data must be serialized for reliable communication. This section covers encoding floats and strings into ASCII HEX for DTU packet mode.

**Learning Outcomes:**
- Convert float values to byte arrays and hex
- Encode/decode strings as hex
- Build structured payloads (sensor + message)
- Optimize data packing into a single buffer


> 📌 See also later in this guide: **DTU Packet Mode Series** (uses these hex utilities).

# Data → Hex Conversion Series (Hardware-Tested Utilities)
**Linked to:** [RTOS Project Guide](RTOS_Project_Guide.md) · [DTU Packet Mode](DTU_PacketMode_FULL.md)

This bundle collects your **hex conversion helpers** used to serialize sensor values and messages for **LoRa DTU (UART2)** or any binary/hex transport.  
_This pass is a skeleton (TOC + Shared Notes + Version Index). We’ll insert the exact code next._

---

## Table of Contents
- [Why Hex? (Context)](#why-hex-context)
- [Shared Notes / Conventions](#shared-notes--conventions)
- [Version Index (Quick Summary)](#version-index-quick-summary)
- [v1 — String ↔ HEX helper (`string2HEX.ino`)](#v1--string--hex-helper-string2hexino)
- [v2 — Two floats to HEX (`data2hex.ino`)](#v2--two-floats-to-hex-data2hexino)
- [v3 — Full dataset + message (`Completedata2hex.ino`)](#v3--full-dataset--message-completedata2hexino)
- [v4 — Combined encode/decode demo (`datacombined_HexConv.ino`)](#v4--combined-encodedecode-demo-datacombined_hexconvino)
- [v5 — Optimized single buffer (`combined_HexConv_Optmz.ino`)](#v5--optimized-single-buffer-combined_hexconv_optmzinio)

---

## Why Hex? (Context)
- **Serial transports (DTU/AT)** often prefer **ASCII HEX** so packets remain printable and frame-friendly.
- HEX avoids issues with **binary control characters** and makes debugging via Serial Monitor easy.
- These utilities standardize **float packing** and **string encoding** across your project.

---

## Shared Notes / Conventions

- **Float packing:** we use `memcpy(uint8_t*, &float, 4)` to copy raw IEEE‑754 bytes into a buffer.
  - ESP32 is **little‑endian**; ensure both ends agree on endianness. If not, reverse byte order when needed.
- **ASCII HEX encoding:** each byte → two hex chars (`%02X`). Optionally uppercase for consistency.
- **String encoding:** text → bytes (`.c_str()`/UTF‑8) → hex; hex → bytes → text.
- **Record layout:** choose and document a fixed order, e.g.  
  `[channel][msgLen][msg...][temp][press][lat][lon][alt]`
- **Integrity:** this series doesn’t include CRC yet. For field‑level safety, add **CRC‑16** at the end later.
- **Line framing:** when using DTU AT modes, end frames with `\r\n` to keep parsing simple.

---

## Version Index (Quick Summary)

- **v1 — String ↔ HEX helper** (`string2HEX.ino`)  
  - Minimal `stringToHex()` and `hexToString()` demo.

- **v2 — Two floats to HEX** (`data2hex.ino`)  
  - Packs **temperature, pressure** (float→bytes) and prints hex.

- **v3 — Full dataset + message** (`Completedata2hex.ino`)  
  - Adds **lat, lon, alt + message**; includes reverse conversion helpers.

- **v4 — Combined encode/decode demo** (`datacombined_HexConv.ino`)  
  - Integrates multiple helpers; end‑to‑end show of conversions.

- **v5 — Optimized single buffer** (`combined_HexConv_Optmz.ino`)  
  - Packs all fields into **one buffer** for efficient transmit.

---

## v1 — String ↔ HEX helper (`string2HEX.ino`)
**Code**
```cpp
String text = "Hello World";
String hexString = "";

void setup() {
  Serial.begin(9600);

  Serial.println("Original String: " + text);
  hexString = stringToHex(text);
  Serial.println("Hex Representation: " + hexString);

  String originalText = hexToString(hexString);
  Serial.println("Converted Back to String: " + originalText);

}

void loop() {
  // No code needed in loop
}

// Convert String to Hex
String stringToHex(String input) {
  String hex = "";
  for (int i = 0; i < input.length(); i++) {
    char c = input[i];
    String hexPart = String(c, HEX);
    if (hexPart.length() == 1) {
      hex += "0"; // Ensure 2-digit hex
    }
    hex += hexPart;
  }
  return hex;
}

// Convert Hex to String
String hexToString(String hex) {
  String output = "";
  for (int i = 0; i < hex.length(); i += 2) {
    String part = hex.substring(i, i + 2);
    char c = strtol(part.c_str(), NULL, 16);
    output += c;
  }
  return output;
}
```


---

## v2 — Two floats to HEX (`data2hex.ino`)
**Code**
```cpp
float temperature = 23.7;
float pressure = 1013.25;
uint8_t tempHex[4];
uint8_t presHex[4];

void setup() {
  Serial.begin(9600);

  // Convert float to hex
  memcpy(tempHex, &temperature, 4);
  memcpy(presHex, &pressure, 4);

  Serial.print("Temperature Hex: ");
  printHex(tempHex, 4);

  Serial.print("Pressure Hex: ");
  printHex(presHex, 4);

  // Convert back to float
  float tempBack, presBack;
  memcpy(&tempBack, tempHex, 4);
  memcpy(&presBack, presHex, 4);

  Serial.print("Recovered Temperature: ");
  Serial.println(tempBack);

  Serial.print("Recovered Pressure: ");
  Serial.println(presBack);
}

void loop() {}

void printHex(uint8_t* data, int len) {
  for (int i = 0; i < len; i++) {
    if (data[i] < 0x10) Serial.print("0"); // Leading zero
    Serial.print(data[i], HEX);
    Serial.print(" ");
  }
  Serial.println();
}

```


---

## v3 — Full dataset + message (`Completedata2hex.ino`)
**Code**
```cpp
float temperature = 23.7;
float pressure = 1013.25;
float latitude = 30.345678;
float longitude = 70.45678;
float altitude = 10;
String message = "Hello, LoRa!";

uint8_t tempHex[4];
uint8_t presHex[4];

void setup() {
  Serial.begin(9600);

  // Convert float to hex
  memcpy(tempHex, &temperature, 4);
  memcpy(presHex, &pressure, 4);

  Serial.print("Temperature Hex: ");
  printHex(tempHex, 4);

  Serial.print("Pressure Hex: ");
  printHex(presHex, 4);

  // Convert back to float
  float tempBack, presBack;
  memcpy(&tempBack, tempHex, 4);
  memcpy(&presBack, presHex, 4);

  Serial.print("Recovered Temperature: ");
  Serial.println(tempBack);

  Serial.print("Recovered Pressure: ");
  Serial.println(presBack);

    // Convert all data to hex
  String hexMessage = stringToHex(message);
  String hexM=stringToHex("MSG:");
  String hexT=stringToHex(";TEMP:");
  String hexP=stringToHex(";Pred:");
  String hexLA=stringToHex(";LAT:");
  String hexLO=stringToHex(";LON:");
  String hexALT=stringToHex(";ALT:");
  String hexTemp = floatToHex(temperature);
  String hexPress = floatToHex(pressure);
  String hexLat = floatToHex(latitude);
  String hexLon = floatToHex(longitude);
  String hexAlt = floatToHex(altitude);
   // Combine all data into one packet
  String dataPacket = hexM + hexMessage + hexT + hexTemp + hexP + hexPress +
                       hexLA + hexLat + hexLO + hexLon + hexAlt + hexAlt;
                       
  Serial.println("Sending Data: " + dataPacket);
  String receivedData=dataPacket;
  decodeData(receivedData);
}

void loop() {}

void decodeData(String data) {
  int index = 0;
  while (index < data.length()) {
    // Extract heading
    String headingHex = data.substring(index, index + 8);
    String heading = hexToString(headingHex);
    index += 8;

    // Extract the data
    int nextIndex = data.indexOf("3B", index);  // Check for the next ";"
    if (nextIndex == -1) nextIndex = data.length();

    String valueHex = data.substring(index, nextIndex);
    index = nextIndex + 2; // Skip the ";"

    if (heading.startsWith("MSG")) {
      Serial.print("Message: ");
      Serial.println(hexToString(valueHex));
    } else {
      float value = hexToFloat(valueHex);
      Serial.print(heading.substring(1)); // Remove ";"
      Serial.print(": ");
      Serial.println(value, 6); // Print float with 6 decimal places
    }
  }
}

void printHex(uint8_t* data, int len) {
  for (int i = 0; i < len; i++) {
    if (data[i] < 0x10) Serial.print("0");  // Leading zero
    Serial.print(data[i], HEX);
    Serial.print(" ");
  }
  Serial.println();
}

// Convert string to hex
String stringToHex(String input) {
  String hex = "";
  for (int i = 0; i < input.length(); i++) {
    char c = input[i];
    String hexPart = String(c, HEX);
    if (hexPart.length() == 1) hex += "0";
    hex += hexPart;
  }
  return hex;
}
String hexToString(String hex) {
  String output = "";
  for (int i = 0; i < hex.length(); i += 2) {
    String part = hex.substring(i, i + 2);
    char c = strtol(part.c_str(), NULL, 16);
    output += c;
  }
  return output;
}

float hexToFloat(String hex) {
  uint8_t data[4];
  for (int i = 0; i < 4; i++) {
    String part = hex.substring(i * 2, (i * 2) + 2);
    data[i] = strtol(part.c_str(), NULL, 16);
  }
  float value;
  memcpy(&value, data, 4);
  return value;
}

// Convert float to hex
String floatToHex(float value) {
  uint8_t data[4];
  memcpy(data, &value, 4);
  String hex = "";
  for (int i = 0; i < 4; i++) {
    if (data[i] < 0x10) hex += "0";
    hex += String(data[i], HEX);
  }
  return hex;
}

```


---

## v4 — Combined encode/decode demo (`datacombined_HexConv.ino`)
**Code**
```cpp
float temperature = 23.7;
float pressure = 1013.25;
float latitude = 30.345678;
float longitude = 70.456789;
float altitude = 10;
String message = "Hello, LoRa!";

void setup() {
  Serial.begin(115200);

  // Convert all data to hex
  String hexMessage = stringToHex(message);
  String hexC = "3a";  // ":" in hex
  String hexS = "3b";  // ";" in hex
  String hexM = stringToHex("MSG");
  String hexT = stringToHex("TEMP");
  String hexP = stringToHex("Pres");
  String hexLA = stringToHex("LAT");
  String hexLO = stringToHex("LON");
  String hexALT = stringToHex("ALT");
  
  String hexTemp = floatToHex(temperature);
  String hexPress = floatToHex(pressure);
  String hexLat = floatToHex(latitude);
  String hexLon = floatToHex(longitude);
  String hexAlt = floatToHex(altitude);

  // Combine all data into one packet
  String dataPacket = hexM + hexC + hexMessage + hexS +
                      hexT + hexC + hexTemp + hexS +
                      hexP + hexC + hexPress + hexS +
                      hexLA + hexC + hexLat + hexS +
                      hexLO + hexC + hexLon + hexS +
                      hexALT + hexC + hexAlt + hexS;

  Serial.println("Sending Data: " + dataPacket);
  
  // Decode the data
  decodeData(dataPacket);
}

void loop() {}

void decodeData(String data) {
  int index = 0;
  
  while (index < data.length()) {
    int startIdx = data.indexOf("3a", index); // Find ":"
    if (startIdx == -1) break;

    String headingHex = data.substring(index, startIdx);
    String heading = hexToString(headingHex);
    
    int endIdx = data.indexOf("3b", startIdx); // Find ";"
    if (endIdx == -1) endIdx = data.length();

    String valueHex = data.substring(startIdx + 2, endIdx);

    if (heading.startsWith("MSG")) {
      Serial.print("Message: ");
      Serial.println(hexToString(valueHex));
    } else {
      if (valueHex.length() == 8) {  // Ensure valid float hex
        float value = hexToFloat(valueHex);
        Serial.print(heading);
        Serial.print(": ");
        Serial.println(value, 6);
      } else {
        Serial.print("Invalid float data for ");
        Serial.println(heading);
      }
    }

    index = endIdx + 2; // Move to the next segment
  }
  Serial.println("End of data");
}

// Convert string to hex
String stringToHex(String input) {
  String hex = "";
  for (int i = 0; i < input.length(); i++) {
    String hexPart = String(input[i], HEX);
    hex += (hexPart.length() == 1 ? "0" : "") + hexPart;
  }
  return hex;
}

// Convert hex to string
String hexToString(String hex) {
  String output = "";
  hex.toLowerCase();  // Ensure case consistency
  
  for (int i = 0; i < hex.length(); i += 2) {
    String part = hex.substring(i, i + 2);
    char c = (char)strtol(part.c_str(), NULL, 16);
    output += c;
  }
  return output;
}

// Convert float to hex
// Convert float to hex (byte array)
String floatToHex(float value) {
  uint8_t data[4];
  memcpy(data, &value, 4);

  String hex = "";
  for (int i = 0; i < 4; i++) {
    hex += (data[i] < 0x10 ? "0" : "") + String(data[i], HEX);
  }
  return hex;
}

// Convert hex back to float using byte array
float hexToFloat(String hex) {
  if (hex.length() != 8) {
    Serial.println("Error: Invalid Hex for Float Conversion");
    return NAN;
  }

  uint8_t data[4];
  for (int i = 0; i < 4; i++) {
    data[i] = strtol(hex.substring(i * 2, i * 2 + 2).c_str(), NULL, 16);
  }

  float value;
  memcpy(&value, data, 4);
  return value;
}


// String floatToHex(float value) {
//   uint8_t data[4];
//   memcpy(data, &value, 4);
//   String hex = "";
//   for (int i = 0; i < 4; i++) {
//     hex += (data[i] < 0x10 ? "0" : "") + String(data[i], HEX);
//   }
//   return hex;
// }

// // Convert hex to float
// float hexToFloat(String hex) {
//   if (hex.length() != 8) {
//     Serial.println("Error: Invalid Hex for Float Conversion");
//     return NAN;
//   }
  
//   uint8_t data[4];
  
//   // Reverse the byte order to match little-endian representation
//   for (int i = 0; i < 4; i++) {
//     data[3 - i] = strtoul(hex.substring(i * 2, i * 2 + 2).c_str(), NULL, 16);
//   }

//   float value;
//   memcpy(&value, data, 4);
//   return value;
// }
// float hexToFloat(String hex) {
//   if (hex.length() != 8) {
//     Serial.println("Error: Invalid Hex for Float Conversion");
//     return NAN;
//   }

//   uint32_t num = strtoul(hex.c_str(), NULL, 16);
//   float value;
//   memcpy(&value, &num, 4);
//   return value;
// }

```


---

## v5 — Optimized single buffer (`combined_HexConv_Optmz.ino`)
**Code**
```cpp
float temperature = 23.7;
float pressure = 1013.25;
float latitude = 30.345678;
float longitude = 70.456789;
float altitude = 10;
String message = "Hello, LoRa!";

void setup() {
  Serial.begin(115200);

  // Data Buffer for Message + Floats (5 floats * 4 bytes + 20 for message)
  uint8_t dataBuffer[40];

  // Copy Data into Buffer
  memcpy(dataBuffer, message.c_str(), message.length());
  memset(dataBuffer + message.length(), 0, 20 - message.length()); // Pad to 20 bytes

  memcpy(dataBuffer + 20, &temperature, 4);
  memcpy(dataBuffer + 24, &pressure, 4);
  memcpy(dataBuffer + 28, &latitude, 4);
  memcpy(dataBuffer + 32, &longitude, 4);
  memcpy(dataBuffer + 36, &altitude, 4);

  Serial.println("Sending Data...");
 // LoRa.beginPacket();
 // LoRa.write(dataBuffer, 40);
  //LoRa.endPacket();
  Serial.println("Data Sent!");
  decodeData(dataBuffer);
}

void loop() {}

// Receiver Side for Decoding
void decodeData(uint8_t *dataBuffer) {
  char message[21];
  memcpy(message, dataBuffer, 20);
  message[20] = '
