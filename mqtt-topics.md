# MQTT Topics & Payload Specification
## Smart Environment Monitoring & Control — Lab Kalibrasi

---

## 1. Broker Configuration

| Parameter | Value |
|-----------|-------|
| Broker | Mosquitto (self-hosted / VPS) |
| Port TCP | 1883 (non-TLS) |
| Port TLS | 8883 (production) |
| Port WebSocket | 9001 (untuk SURGE Dashboard) |
| QoS Default | 1 (at least once) |
| Keep Alive | 60 seconds |
| Client ID | `esp32-lab-kalibrasi-01` |
| Username | `lab_device_01` |
| Password | `(env variable)` |
| LWT Topic | `lab-kalibrasi/system/status` |
| LWT Payload | `offline` |
| Clean Session | false |

---

## 2. Topic Hierarchy

```
lab-kalibrasi/                         # Root namespace
│
├── sensor/                            # Sensor data (ESP32 → Broker)
│   ├── temperature                    # Suhu ruangan
│   ├── humidity                       # Kelembaban ruangan
│   └── raw                            # Data mentah (debug)
│
├── control/                           # Control commands
│   ├── relay/
│   │   ├── state                      # Relay state aktual (ESP32 → Broker)
│   │   └── command                    # Command dari dashboard (Broker → ESP32)
│   ├── mode                           # Set mode: auto/manual/schedule
│   └── threshold/
│       ├── temp_min                   # Set batas suhu minimum
│       ├── temp_max                   # Set batas suhu maksimum
│       ├── hum_min                    # Set batas kelembaban minimum
│       └── hum_max                    # Set batas kelembaban maksimum
│
├── alarm/                             # Alarm events
│   ├── active                         # Alarm status (true/false)
│   ├── type                           # Tipe alarm
│   └── history                        # Alarm log
│
├── system/                            # System info
│   ├── status                         # online/offline (LWT)
│   ├── uptime                         # Waktu hidup (seconds)
│   ├── wifi_rssi                      # Sinyal WiFi (dBm)
│   ├── ip_address                     # IP address aktif
│   ├── connection_type                # wifi / ethernet
│   ├── sd_usage                       # Penggunaan SD Card (%)
│   ├── free_heap                      # Free memory ESP32 (bytes)
│   └── firmware                       # Versi firmware
│
└── config/                            # Configuration (Broker → ESP32)
    ├── interval                       # Interval pembacaan sensor (seconds)
    ├── hysteresis                     # Nilai hysteresis (% RH)
    └── calibration/
        ├── temp_offset                # Offset koreksi suhu
        └── hum_offset                 # Offset koreksi kelembaban
```

---

## 3. Payload Specifications

### 3.1 Sensor Data

**Topic**: `lab-kalibrasi/sensor/temperature`
**Direction**: ESP32 → Broker
**QoS**: 1
**Retain**: true
**Interval**: setiap 5 detik

```json
{
  "value": 23.5,
  "unit": "°C",
  "timestamp": "2026-04-14T10:30:00+07:00",
  "status": "normal"
}
```

**Topic**: `lab-kalibrasi/sensor/humidity`

```json
{
  "value": 52.3,
  "unit": "%RH",
  "timestamp": "2026-04-14T10:30:00+07:00",
  "status": "normal"
}
```

Status values: `normal`, `warning`, `critical`, `error`

---

### 3.2 Control Commands

**Topic**: `lab-kalibrasi/control/relay/command`
**Direction**: Dashboard → Broker → ESP32
**QoS**: 1
**Retain**: false

```json
{
  "action": "ON",
  "source": "dashboard",
  "timestamp": "2026-04-14T10:31:00+07:00"
}
```

**Topic**: `lab-kalibrasi/control/relay/state`
**Direction**: ESP32 → Broker (feedback aktual)

```json
{
  "state": "ON",
  "since": "2026-04-14T10:31:02+07:00",
  "duration_seconds": 120,
  "triggered_by": "auto"
}
```

**Topic**: `lab-kalibrasi/control/mode`
**Direction**: Dashboard → ESP32

```json
{
  "mode": "auto",
  "timestamp": "2026-04-14T10:00:00+07:00"
}
```

Values: `auto`, `manual`, `schedule`

---

### 3.3 Threshold Configuration

**Topic**: `lab-kalibrasi/control/threshold/hum_min`
**Direction**: Dashboard → ESP32
**QoS**: 1
**Retain**: true

```json
{
  "value": 45.0,
  "unit": "%RH",
  "set_by": "operator",
  "timestamp": "2026-04-14T08:00:00+07:00"
}
```

### 3.4 Alarm Events

**Topic**: `lab-kalibrasi/alarm/active`
**Direction**: ESP32 → Broker

```json
{
  "active": true,
  "type": "humidity_low",
  "severity": "warning",
  "value": 43.2,
  "threshold": 45.0,
  "message": "Kelembaban di bawah batas minimum",
  "timestamp": "2026-04-14T10:32:00+07:00"
}
```

Severity levels: `info`, `warning`, `critical`
Alarm types: `temp_high`, `temp_low`, `humidity_high`, `humidity_low`, `sensor_error`, `connection_lost`

---

### 3.5 System Status

**Topic**: `lab-kalibrasi/system/status`
**Direction**: ESP32 → Broker (LWT)
**Retain**: true

```json
{
  "status": "online",
  "uptime": 1326180,
  "wifi_rssi": -45,
  "ip": "192.168.1.100",
  "connection": "wifi",
  "sd_usage_pct": 12.5,
  "free_heap": 185320,
  "firmware": "1.0.0",
  "timestamp": "2026-04-14T10:30:00+07:00"
}
```

---

## 4. MQTT ke SURGE Dashboard Mapping

| MQTT Topic | SURGE Widget | Tipe |
|------------|-------------|------|
| `sensor/temperature` | Gauge + Line Chart | Real-time + Historical |
| `sensor/humidity` | Gauge + Line Chart | Real-time + Historical |
| `control/relay/state` | Toggle indicator | Status |
| `control/mode` | Dropdown / Button group | Control |
| `alarm/active` | Alert banner | Event |
| `system/status` | Status badge | System |
| `system/uptime` | Text display | Info |
| `system/wifi_rssi` | Signal bar | Info |

---

## 5. Subscribe / Publish Matrix

| Topic Pattern | ESP32 | SURGE Dashboard | Telegram Bot |
|---------------|-------|-----------------|--------------|
| `sensor/#` | **PUB** | SUB | SUB |
| `control/relay/state` | **PUB** | SUB | SUB |
| `control/relay/command` | SUB | **PUB** | — |
| `control/mode` | SUB | **PUB** | — |
| `control/threshold/#` | SUB | **PUB** | — |
| `alarm/#` | **PUB** | SUB | SUB |
| `system/#` | **PUB** | SUB | — |
| `config/#` | SUB | **PUB** | — |
