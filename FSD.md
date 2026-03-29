# Self Detecting Bookshelf - Shelf-tection IoT Project

## Document Information

| Field | Value  |
|--|--|
| Version | 1.1 |
| Status | Draft |
| Created | 2026-03-30 |

## 1. Project Description

### 1.1 Purpose
This document specifies the functional requirement to make an Internet of Things based system designed to monitor library shelves and detect misplaced books automatically.

### 1.2. System Block Diagram
// Lorem Ipsum

### 1.3. Context Explanation
// for 1.2.

### 1.4. Goals
1. Automatically detect book placement and removal event
2. Validate events using ToF sensor
3. Identify location of misplaced books using RFID
4. Display status in TFT LCD

## 2. Hardware Specification

| Component | Description  |
|--|--|
| Microcontroller | ESP32-S3 |
| Load Cell | 20kg single point |
| ADC | HX711 |
| RFID Reader | MFRC522 |
| ToF Sensor | VL53L0X |
| Display | TFT LCD 1.3 inch ST7789 |
| WiFi | Built-in ESP32-S3 WiFi |


### 2.1 PlatformIO Build Configuration

The project uses PlatformIO build system with build config as follows

```
[env:esp32]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
```


## 3. Functional Behavior

### 3.1 Weight Detection
- WGT-001: System shall detect book placement using load cell
- WGT-002: System shall detect book removal using load cell
- WGT-003: Weight resolution shall be 1–5 grams
- WGT-004: Sampling interval shall be 500ms–1s

### 3.2 Time-Of-Flight Validation
- TOF-001: System shall detect interaction using ToF sensor
- TOF-002: System shall validate weight change with distance change
- TOF-003: System shall reject invalid events
- TOF-004: Detection range shall be 2–10 cm

### 3.3 RFID Identification
- RFID-001: System shall read RFID tag
- RFID-002: System shall identify book UID
- RFID-003: RFID range shall be 2–5 cm
- RFID-004: Detection accuracy shall be ≥ 95%

### 3.4 Misplaced Book Detection
- MIS-001: System shall compare book ID with shelf ID
- MIS-002: System shall detect misplaced books
- MIS-003: System shall trigger alert on mismatch

### 3.5 TFT LCD Display
- LCD-001: System shall display shelf status
- LCD-002: System shall display book added
- LCD-003: System shall display book removed
- LCD-004: System shall display misplaced alert
  
### 3.6 Wi-Fi Monitoring
- WIFI-001: System shall send data to cloud
- WIFI-002: System shall transmit shelf ID
- WIFI-003: System shall transmit book ID
- WIFI-004: System shall transmit event and time

## 4. Non-functional Requirements

| Metric  | Target |
| -- | -- |
| Boot time     | < 5 seconds   |
| WiFi connect  | < 15 seconds  |
| LED timing accuracy | ±10 ms  |
| OTA reliability  | No firmware corruption |

## 4. Project Structure

### 4.1. Firmware Architecture
```
shelf-tection/
├── src/
│   ├── main.cpp
│   ├── loadcell.cpp
│   ├── loadcell.h
│   ├── tof.cpp
│   ├── tof.h
│   ├── rfid.cpp
│   ├── rfid.h
│   ├── lcd.cpp
│   ├── lcd.h
│   ├── wifi.cpp
│   └── wifi.h
│
├── lib/
│   ├── sensor_helper.cpp
│   ├── sensor_helper.h
│   ├── display_helper.cpp
│   └── display_helper.h
│
├── docs/
│   └── FSD.md
│
├── include/
├── platformio.ini
└── README.md

```

## 5. Constraints
1. System SHALL use ESP32 microcontroller
2. System SHALL use load cell and HX711
3. System SHALL use RFID MFRC522
4. System SHALL use ToF VL53L0X
5. System SHALL use TFT LCD ST7789
6. System SHALL operate indoors
7. System is for library shelf monitoring only

## Revision History

| Version | Date  | Author | Changes
|--|--|--| -- |
| 1.0 | 2026-02-21 | - | Initial specification
