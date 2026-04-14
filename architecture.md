# Arsitektur Sistem
## Smart Environment Monitoring & Control — Lab Kalibrasi

---

## 1. Arsitektur Umum (High-Level)

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                        PHYSICAL LAYER (Field Level)                        ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                            ║
║  ┌─────────────────┐    ┌──────────────┐    ┌─────────────────────────┐    ║
║  │  SHT20/30 RS485 │    │  Nextion HMI │    │  Humidifier + Relay 30A │    ║
║  │  Temp & Humidity │    │  3.5" / 4.3" │    │  AC 220V               │    ║
║  │  Sensor          │    │  Touchscreen │    │                         │    ║
║  └────────┬────────┘    └──────┬───────┘    └────────────┬────────────┘    ║
║           │ RS485               │ UART                    │ GPIO           ║
║           │ Modbus RTU          │                         │                ║
╠═══════════╪═════════════════════╪═════════════════════════╪════════════════╣
║           │          GATEWAY LAYER (ESP32)                │                ║
║           │                                               │                ║
║  ┌────────▼───────────────────────────────────────────────▼────────────┐   ║
║  │                        ESP32-WROOM-32                              │   ║
║  │                                                                    │   ║
║  │  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌───────┐  ┌──────────┐ │   ║
║  │  │ Modbus   │  │  MQTT    │  │ HMI    │  │ Relay │  │ SD Card  │ │   ║
║  │  │ Master   │  │ Client   │  │ Driver │  │ Ctrl  │  │ Logger   │ │   ║
║  │  └──────────┘  └──────────┘  └────────┘  └───────┘  └──────────┘ │   ║
║  │                                                                    │   ║
║  │  ┌──────────┐  ┌──────────┐  ┌────────┐  ┌───────┐  ┌──────────┐ │   ║
║  │  │ WiFi     │  │ Ethernet │  │ RTC    │  │ Buzzer│  │ Telegram │ │   ║
║  │  │ Manager  │  │ W5500    │  │ DS3231 │  │ Alarm │  │ Bot      │ │   ║
║  │  └──────────┘  └──────────┘  └────────┘  └───────┘  └──────────┘ │   ║
║  │                                                                    │   ║
║  └──────────────────────┬──────────────┬──────────────────────────────┘   ║
║                         │ WiFi         │ Ethernet                         ║
╠═════════════════════════╪══════════════╪══════════════════════════════════╣
║                         │   NETWORK LAYER                                 ║
║                         │              │                                  ║
║              ┌──────────▼──────────────▼──────────┐                      ║
║              │        Network Switch / Router      │                      ║
║              │        (LAN / Internet Access)      │                      ║
║              └──────────────────┬──────────────────┘                      ║
║                                 │                                         ║
╠═════════════════════════════════╪═════════════════════════════════════════╣
║                                 │   CLOUD / SERVER LAYER                  ║
║                                 │                                         ║
║              ┌──────────────────▼──────────────────┐                      ║
║              │         MQTT Broker (Mosquitto)      │                      ║
║              │         Port 1883 / 8883 (TLS)       │                      ║
║              └────────┬──────────────────┬─────────┘                      ║
║                       │                  │                                ║
║            ┌──────────▼──────┐   ┌───────▼────────────┐                  ║
║            │ SURGE Dashboard │   │   Telegram Bot API  │                  ║
║            │ (Visualization) │   │   (Notification)    │                  ║
║            │                 │   │                     │                  ║
║            │ • Real-time     │   │ • Alert Out-of-Range│                  ║
║            │ • Historical    │   │ • Daily Report      │                  ║
║            │ • Export CSV    │   │ • System Status     │                  ║
║            └─────────────────┘   └─────────────────────┘                  ║
║                                                                           ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

---

## 2. Arsitektur Hardware Detail

### 2.1 Block Diagram ESP32 Gateway

```
                                    ┌─────────────────────────────────┐
                                    │         ESP32-WROOM-32          │
                                    │                                 │
    ┌──────────┐   RS485            │  GPIO16 (RX2) ◄── RS485        │
    │ SHT20/30 ├───(A/B)───────────┤  GPIO17 (TX2) ──► Transceiver  │
    │  Sensor   │   Modbus RTU      │  GPIO4  ──► DE/RE (MAX485)     │
    └──────────┘                    │                                 │
                                    │                                 │
    ┌──────────┐   UART             │  GPIO26 (RX) ◄── Nextion RX    │
    │ Nextion  ├───(TX/RX)──────────┤  GPIO27 (TX) ──► Nextion TX    │
    │  HMI     │                    │                                 │
    └──────────┘                    │                                 │
                                    │                                 │
    ┌──────────┐   SPI              │  GPIO23 (MOSI)                 │
    │ W5500    ├────────────────────┤  GPIO19 (MISO)                 │
    │ Ethernet │                    │  GPIO18 (SCK)                  │
    └──────────┘                    │  GPIO5  (CS)                   │
                                    │                                 │
    ┌──────────┐   SPI              │  GPIO13 (MOSI)                 │
    │ SD Card  ├────────────────────┤  GPIO12 (MISO)                 │
    │ Module   │                    │  GPIO14 (SCK)                  │
    └──────────┘                    │  GPIO15 (CS)                   │
                                    │                                 │
    ┌──────────┐   I2C              │  GPIO21 (SDA)                  │
    │ RTC      ├────────────────────┤  GPIO22 (SCL)                  │
    │ DS3231   │                    │                                 │
    └──────────┘                    │                                 │
                                    │                                 │
    ┌──────────┐   GPIO             │  GPIO25 ──► Relay Signal       │
    │ Relay    ├────────────────────┤                                 │
    │ 30A      │                    │                                 │
    └──────────┘                    │                                 │
                                    │                                 │
    ┌──────────┐   GPIO             │  GPIO33 ──► Buzzer             │
    │ Buzzer   ├────────────────────┤                                 │
    └──────────┘                    │                                 │
                                    │                                 │
    ┌──────────┐   GPIO             │  GPIO32 ──► LED Green          │
    │ LED RGB  ├────────────────────┤  GPIO34 ──► LED Yellow         │
    │ Indicator│                    │  GPIO35 ──► LED Red            │
    └──────────┘                    │                                 │
                                    └─────────────────────────────────┘
```

### 2.2 Pin Mapping Table

| Fungsi | Pin ESP32 | Protokol | Keterangan |
|--------|-----------|----------|------------|
| RS485 TX | GPIO17 (TX2) | UART2 | Ke MAX485 DI |
| RS485 RX | GPIO16 (RX2) | UART2 | Dari MAX485 RO |
| RS485 DE/RE | GPIO4 | Digital | Direction control MAX485 |
| Nextion TX | GPIO27 | Software Serial | Ke Nextion RX |
| Nextion RX | GPIO26 | Software Serial | Dari Nextion TX |
| W5500 MOSI | GPIO23 | SPI (VSPI) | Ethernet module |
| W5500 MISO | GPIO19 | SPI (VSPI) | Ethernet module |
| W5500 SCK | GPIO18 | SPI (VSPI) | Ethernet module |
| W5500 CS | GPIO5 | SPI (VSPI) | Chip select |
| SD MOSI | GPIO13 | SPI (HSPI) | SD Card module |
| SD MISO | GPIO12 | SPI (HSPI) | SD Card module |
| SD SCK | GPIO14 | SPI (HSPI) | SD Card module |
| SD CS | GPIO15 | SPI (HSPI) | Chip select |
| RTC SDA | GPIO21 | I2C | DS3231 data |
| RTC SCL | GPIO22 | I2C | DS3231 clock |
| Relay Signal | GPIO25 | Digital OUT | Ke relay driver |
| Buzzer | GPIO33 | Digital OUT / PWM | Active buzzer |
| LED Green | GPIO32 | Digital OUT | Status normal |
| LED Yellow | GPIO34 | Digital OUT | Status warning |
| LED Red | GPIO35 | Digital OUT | Status critical |

---

## 3. Arsitektur Software

### 3.1 Firmware Architecture (ESP32)

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│                                                             │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌─────────┐ │
│  │  Control   │  │ Scheduler │  │  Alarm    │  │ Config  │ │
│  │  Engine    │  │ (Cron)    │  │  Manager  │  │ Manager │ │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘  └────┬────┘ │
│        │              │              │              │       │
├────────┼──────────────┼──────────────┼──────────────┼───────┤
│        │       MIDDLEWARE LAYER      │              │       │
│        │                             │              │       │
│  ┌─────▼──────────────▼──────────────▼──────────────▼────┐  │
│  │              State Machine / Task Scheduler            │  │
│  │              (FreeRTOS Tasks)                          │  │
│  └───┬─────┬─────────┬──────────┬──────────┬────────┬────┘  │
│      │     │         │          │          │        │       │
├──────┼─────┼─────────┼──────────┼──────────┼────────┼───────┤
│      │     │  DRIVER / HAL LAYER │          │        │       │
│      │     │         │          │          │        │       │
│  ┌───▼──┐┌─▼───┐ ┌───▼──┐ ┌────▼───┐ ┌───▼──┐ ┌──▼────┐  │
│  │Modbus││MQTT  │ │Nextion│ │SD Card │ │Relay │ │Telegram│ │
│  │RTU   ││Client│ │Driver │ │+ RTC   │ │GPIO  │ │HTTP   │  │
│  └──────┘└──────┘ └──────┘ └────────┘ └──────┘ └───────┘  │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                    HARDWARE ABSTRACTION                     │
│  UART2 | WiFi/ETH | SoftSerial | SPI | I2C | GPIO         │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 FreeRTOS Task Design

| Task | Core | Priority | Interval | Fungsi |
|------|------|----------|----------|--------|
| `taskReadSensor` | Core 1 | High | 2 detik | Baca sensor via Modbus RTU |
| `taskMQTTPublish` | Core 0 | Medium | 5 detik | Kirim data ke MQTT Broker |
| `taskUpdateHMI` | Core 1 | Medium | 2 detik | Update tampilan Nextion |
| `taskControlLogic` | Core 1 | High | 1 detik | Logika kontrol relay + hysteresis |
| `taskSDLogging` | Core 0 | Low | 60 detik | Simpan data ke SD Card |
| `taskNetworkManager` | Core 0 | High | 10 detik | Monitor WiFi/ETH, failover |
| `taskAlarmCheck` | Core 1 | High | 1 detik | Cek threshold, trigger buzzer/telegram |
| `taskTelegramBot` | Core 0 | Low | On-event | Kirim notifikasi alert |

### 3.3 State Machine — Control Logic

```
                    ┌─────────────────┐
                    │                 │
                    │     IDLE        │ ◄── Power ON / Init
                    │  (Baca Sensor)  │
                    │                 │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  CHECK MODE     │
                    │  Auto/Manual/   │
                    │  Schedule?      │
                    └──┬─────┬─────┬──┘
                       │     │     │
              ┌────────▼┐ ┌──▼──┐ ┌▼────────┐
              │  AUTO   │ │MANUAL│ │SCHEDULE │
              │         │ │     │ │         │
              └────┬────┘ └──┬──┘ └────┬────┘
                   │         │         │
         ┌─────────▼─────────▼─────────▼─────────┐
         │          EVALUATE CONDITION             │
         │                                         │
         │  IF humidity < LOW_THRESHOLD (45%):     │
         │    → HUMIDIFIER ON                      │
         │                                         │
         │  IF humidity > HIGH_THRESHOLD (55%):    │
         │    → HUMIDIFIER OFF                     │
         │                                         │
         │  IF temp/humidity OUT OF RANGE:         │
         │    → TRIGGER ALARM                      │
         │                                         │
         └─────────────────┬───────────────────────┘
                           │
                  ┌────────▼────────┐
                  │   LOG & PUBLISH │
                  │   • SD Card     │
                  │   • MQTT        │
                  │   • HMI Update  │
                  └────────┬────────┘
                           │
                           ▼
                    (Loop ke IDLE)
```

---

## 4. Arsitektur MQTT & SURGE Dashboard

### 4.1 MQTT Broker Setup

```
┌─────────────────────────────────────────┐
│           Mosquitto MQTT Broker          │
│                                         │
│  • Port 1883 (non-TLS)                 │
│  • Port 8883 (TLS) — production        │
│  • Port 9001 (WebSocket) — dashboard   │
│                                         │
│  • Auth: username/password              │
│  • ACL: topic-based access control      │
│                                         │
│  Deploy: Docker / VPS / Local Server    │
└─────────────────────────────────────────┘
```

### 4.2 MQTT Topic Structure

```
lab-kalibrasi/
├── sensor/
│   ├── temperature          # float, °C          (publish: ESP32)
│   ├── humidity             # float, % RH        (publish: ESP32)
│   └── status               # online/offline     (publish: ESP32, LWT)
│
├── control/
│   ├── relay/state          # ON/OFF             (publish: ESP32)
│   ├── relay/command        # ON/OFF             (subscribe: ESP32)
│   ├── mode                 # auto/manual/sched  (subscribe: ESP32)
│   └── threshold/           
│       ├── temp_min         # float              (subscribe: ESP32)
│       ├── temp_max         # float              (subscribe: ESP32)
│       ├── hum_min          # float              (subscribe: ESP32)
│       └── hum_max          # float              (subscribe: ESP32)
│
├── alarm/
│   ├── active               # true/false         (publish: ESP32)
│   ├── type                 # temp/humidity/sys  (publish: ESP32)
│   └── message              # string             (publish: ESP32)
│
├── system/
│   ├── uptime               # seconds            (publish: ESP32)
│   ├── wifi_rssi             # dBm               (publish: ESP32)
│   ├── ip_address            # string             (publish: ESP32)
│   ├── connection_type       # wifi/ethernet      (publish: ESP32)
│   ├── sd_card_usage         # percentage         (publish: ESP32)
│   └── firmware_version      # string             (publish: ESP32)
│
└── config/
    ├── interval              # seconds            (subscribe: ESP32)
    ├── hysteresis            # float              (subscribe: ESP32)
    └── calibration_offset/
        ├── temperature       # float              (subscribe: ESP32)
        └── humidity          # float              (subscribe: ESP32)
```

### 4.3 MQTT Payload Format (JSON)

```json
// Sensor Data — published every 5 seconds
{
  "topic": "lab-kalibrasi/sensor/temperature",
  "payload": {
    "value": 23.5,
    "unit": "°C",
    "timestamp": "2026-04-14T10:30:00+07:00",
    "sensor_id": "SHT30-RS485-01"
  }
}

// Control Command — from dashboard
{
  "topic": "lab-kalibrasi/control/relay/command",
  "payload": {
    "action": "ON",
    "source": "dashboard",
    "user": "operator-1",
    "timestamp": "2026-04-14T10:31:00+07:00"
  }
}

// Alarm Event
{
  "topic": "lab-kalibrasi/alarm/active",
  "payload": {
    "active": true,
    "type": "humidity_low",
    "value": 38.2,
    "threshold": 45.0,
    "message": "Kelembaban di bawah batas minimum!",
    "timestamp": "2026-04-14T10:32:00+07:00"
  }
}
```

### 4.4 SURGE Dashboard Layout

```
┌─────────────────────────────────────────────────────────────────┐
│  SURGE Dashboard — Lab Kalibrasi Environment Monitor            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │    TEMPERATURE   │  │    HUMIDITY       │  │   HUMIDIFIER │  │
│  │                  │  │                  │  │              │  │
│  │    🌡 23.5°C     │  │    💧 52.3% RH   │  │   ● ON      │  │
│  │                  │  │                  │  │              │  │
│  │  Range: 21-25°C  │  │  Range: 45-55%   │  │  Mode: AUTO  │  │
│  │  Status: NORMAL  │  │  Status: NORMAL  │  │              │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  HISTORICAL CHART (24 Hours)                             │  │
│  │                                                          │  │
│  │  Temp ───  Humidity ─ ─ ─  Threshold ·····              │  │
│  │                                                          │  │
│  │  26°│          ╱╲                               60%     │  │
│  │  25°│     ╱╲  ╱  ╲      ╱╲                     55%     │  │
│  │  24°│────╱──╲╱────╲────╱──╲────────── ← max    50%     │  │
│  │  23°│   ╱         ╲  ╱    ╲                    45%     │  │
│  │  22°│──╱───────────╲╱──────╲───────── ← min    40%     │  │
│  │  21°│ ╱                     ╲                   35%     │  │
│  │     └────┬────┬────┬────┬────┬────┬────┬────┐          │  │
│  │        00:00 03:00 06:00 09:00 12:00 15:00 18:00       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─────────────────────────────┐  ┌──────────────────────────┐ │
│  │  SYSTEM STATUS              │  │  ALARM LOG               │ │
│  │                             │  │                          │ │
│  │  WiFi: Connected (-45 dBm) │  │  10:32 ⚠ Hum low 38.2% │ │
│  │  Uptime: 15d 6h 23m        │  │  10:35 ✓ Hum normal     │ │
│  │  SD Card: 12% used         │  │  ...                     │ │
│  │  Firmware: v1.0.0           │  │                          │ │
│  └─────────────────────────────┘  └──────────────────────────┘ │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  [Export CSV]  [Set Threshold]  [Change Mode]  [Silence] │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Arsitektur Enclosure / Casing

```
  Wall Mount — Tampak Depan
  ┌─────────────────────────────────────────┐
  │  ┌───────────────────────────────────┐  │
  │  │                                   │  │
  │  │        NEXTION HMI DISPLAY        │  │
  │  │           3.5" / 4.3"             │  │
  │  │                                   │  │
  │  └───────────────────────────────────┘  │
  │                                         │
  │  ● LED Green  ● LED Yellow  ● LED Red  │
  │                                         │
  │  ┌────────┐                ┌──────────┐ │
  │  │ SENSOR │ (bisa external)│  BUZZER  │ │
  │  │ Probe  │                └──────────┘ │
  │  └────────┘                             │
  │                                         │
  │  Smart Calibration Lab Monitor  v1.0    │
  └─────────────────────────────────────────┘

  Tampak Belakang / Dalam
  ┌─────────────────────────────────────────┐
  │                                         │
  │  ┌──────────┐  ┌─────────┐  ┌────────┐ │
  │  │  ESP32   │  │  PSU    │  │ Relay  │ │
  │  │  Board   │  │ 5V/12V  │  │  30A   │ │
  │  └──────────┘  └─────────┘  └────────┘ │
  │                                         │
  │  ┌──────────┐  ┌─────────┐  ┌────────┐ │
  │  │  MAX485  │  │  W5500  │  │ SD+RTC │ │
  │  │  Module  │  │ Ethernet│  │ Module │ │
  │  └──────────┘  └─────────┘  └────────┘ │
  │                                         │
  │  Terminal Block:                        │
  │  [AC IN] [Humidifier OUT] [Sensor RS485]│
  │  [ETH Port] [USB (Programming)]        │
  └─────────────────────────────────────────┘
```

### Dimensi Estimasi
- **Lebar**: 25–30 cm
- **Tinggi**: 20–25 cm
- **Kedalaman**: 8–10 cm
- **Material**: ABS plastic / Sheet metal
- **Proteksi**: IP54 (dustproof + splash-proof)
- **Mounting**: Wall bracket + DIN rail (internal)

---

## 6. Diagram Kelistrikan (Power)

```
AC 220V ──► Fuse 5A ──► PSU 12V/3A ──┬──► ESP32 (via regulator 5V)
                                       ├──► Nextion HMI (5V/12V)
                                       ├──► RS485 Sensor (5V-24V)
                                       ├──► W5500 Module (3.3V)
                                       ├──► SD Card + RTC (3.3V)
                                       └──► LED + Buzzer (5V)

AC 220V ──► Fuse 30A ──► Relay 30A ──► Humidifier
                          ▲
                          │ Signal dari ESP32 GPIO25
                          │ (via optocoupler isolation)
```

> **PENTING**: Jalur AC untuk humidifier **HARUS** dipisahkan dari jalur daya modul ESP32 untuk keamanan. Gunakan **optocoupler** pada relay untuk isolasi galvanik.
