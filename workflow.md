# Workflow
## Alur Kerja Sistem & Pengembangan

---

## 1. Workflow Sistem (Operational)

### 1.1 Alur Utama — Monitoring & Control

```
┌─────────┐     ┌──────────────┐     ┌────────────────┐     ┌───────────────┐
│  START  │────►│ Inisialisasi │────►│ Baca Sensor    │────►│ Validasi Data │
│         │     │ ESP32 + All  │     │ RS485 Modbus   │     │ (NaN check)   │
└─────────┘     │ Peripherals  │     │ Temp & Humidity│     └───────┬───────┘
                └──────────────┘     └────────────────┘             │
                                                              ┌─────▼──────┐
                                                              │ Data Valid?│
                                                              └──┬──────┬──┘
                                                           Ya   │      │  Tidak
                                                    ┌───────────▼┐  ┌──▼──────────┐
                                                    │ Proses Data│  │ Log Error   │
                                                    └──────┬─────┘  │ Retry (3x)  │
                                                           │        └─────────────┘
                       ┌───────────────────────────────────┤
                       │               │                   │
              ┌────────▼────────┐ ┌────▼──────────┐ ┌─────▼──────────┐
              │ Update HMI      │ │ Publish MQTT  │ │ Log ke SD Card │
              │ Nextion Display │ │ ke Broker     │ │ (setiap 60s)   │
              └─────────────────┘ └───────────────┘ └────────────────┘
                       │
              ┌────────▼──────────────┐
              │ Cek Mode Operasi      │
              │ AUTO / MANUAL / SCHED │
              └──┬─────────┬─────────┬┘
                 │         │         │
        ┌────────▼──┐ ┌───▼────┐ ┌──▼─────────┐
        │   AUTO    │ │ MANUAL │ │  SCHEDULE  │
        │           │ │        │ │            │
        │ Cek       │ │ Tunggu │ │ Cek Jadwal │
        │ Threshold │ │ Command│ │ Cron Time  │
        │ + Hyster. │ │ MQTT/  │ │            │
        │           │ │ HMI    │ │            │
        └─────┬─────┘ └───┬────┘ └──────┬─────┘
              │            │             │
              └────────────┼─────────────┘
                           │
                  ┌────────▼────────┐
                  │ Evaluasi:       │
                  │ ON/OFF Relay?   │
                  └────────┬────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
     ┌────────▼──┐  ┌──────▼─────┐  ┌──▼──────────┐
     │ Relay ON  │  │ Relay OFF  │  │ No Change   │
     │ Humidifier│  │ Humidifier │  │ (Hysteresis)│
     └───────────┘  └────────────┘  └─────────────┘
                           │
                  ┌────────▼────────┐
                  │ Cek Alarm       │
                  │ Out-of-range?   │
                  └──┬──────────┬───┘
                     │          │
              ┌──────▼───┐  ┌──▼──────────────┐
              │ NORMAL   │  │ ALARM           │
              │ LED Hijau│  │ Buzzer ON       │
              │          │  │ LED Merah       │
              └──────────┘  │ Telegram Alert  │
                            └─────────────────┘
                     │
                     ▼
              (Loop kembali ke Baca Sensor)
```

### 1.2 Alur Hysteresis Control

```
Kelembaban (% RH)

  60% ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ BATAS ATAS (max standar)
                  
  55% ─────────── HIGH_THRESHOLD (Humidifier OFF di sini)
       │         │
       │  ZONA   │
       │  DEAD   │ ← Relay TIDAK berubah state di zona ini
       │  BAND   │    (mencegah relay hunting / chattering)
       │         │
  45% ─────────── LOW_THRESHOLD (Humidifier ON di sini)
  
  40% ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ BATAS BAWAH (min standar)


Contoh skenario:
  Humidity = 43% → ON  (di bawah LOW_THRESHOLD)
  Humidity = 48% → tetap ON  (masih di dead band, state tidak berubah)
  Humidity = 56% → OFF (di atas HIGH_THRESHOLD)
  Humidity = 52% → tetap OFF (masih di dead band)
  Humidity = 44% → ON  (turun di bawah LOW_THRESHOLD lagi)
```

### 1.3 Alur Failover Koneksi

```
┌──────────────┐
│ Network Check│
│ (setiap 10s) │
└──────┬───────┘
       │
  ┌────▼─────┐     Ya    ┌─────────────────┐
  │ WiFi OK? ├──────────►│ Gunakan WiFi    │
  └────┬─────┘           │ Publish MQTT    │
       │ Tidak           └─────────────────┘
  ┌────▼──────────┐  Ya  ┌─────────────────┐
  │ Ethernet OK?  ├─────►│ Gunakan Ethernet│
  └────┬──────────┘      │ Publish MQTT    │
       │ Tidak           └─────────────────┘
  ┌────▼──────────┐
  │ OFFLINE MODE  │
  │ • Log ke SD   │
  │ • HMI tetap   │
  │ • Buzzer alert│
  │ • Retry tiap  │
  │   30 detik    │
  └───────────────┘
```

---

## 2. Workflow Pengembangan (Development)

### 2.1 Fase Pengembangan

```
Phase 1              Phase 2              Phase 3              Phase 4
DESIGN               HARDWARE             SOFTWARE             TESTING
(2 minggu)           (3 minggu)           (4 minggu)           (3 minggu)
                                                               
┌──────────┐        ┌──────────┐        ┌──────────┐        ┌──────────┐
│ Analisis │        │ Procurement│       │ Firmware │        │ Unit Test│
│ Kebutuhan│        │ Komponen  │        │ ESP32    │        │ per modul│
├──────────┤        ├──────────┤        ├──────────┤        ├──────────┤
│ Desain   │        │ Wiring &  │        │ MQTT     │        │ Integrasi│
│ Arsitektur│       │ Assembly  │        │ Client   │        │ Test     │
├──────────┤        ├──────────┤        ├──────────┤        ├──────────┤
│ Desain   │        │ Enclosure │        │ HMI      │        │ Stress   │
│ HMI      │        │ Fabrication│       │ Design   │        │ Test     │
├──────────┤        ├──────────┤        ├──────────┤        ├──────────┤
│ MQTT     │        │ Power     │        │ Dashboard│        │ Uji di   │
│ Topic    │        │ Testing   │        │ Setup    │        │ Lab      │
│ Design   │        │           │        │          │        │ Kalibrasi│
└──────────┘        └──────────┘        └──────────┘        └──────────┘
     │                   │                   │                    │
     ▼                   ▼                   ▼                    ▼
 Dokumen            Prototype           Firmware v1.0        Laporan
 Desain             Hardware            + Dashboard          Pengujian
```

### 2.2 Milestone & Deliverables

| No | Milestone | Deliverable | Target Durasi |
|----|-----------|-------------|---------------|
| 1 | Proposal disetujui | Dokumen proposal skripsi | Minggu 1-2 |
| 2 | Komponen lengkap | Semua hardware tersedia | Minggu 3-4 |
| 3 | Hardware assembled | Prototype terpasang di breadboard | Minggu 5-6 |
| 4 | Sensor + Modbus working | Data suhu & kelembaban terbaca | Minggu 6 |
| 5 | HMI Display working | Data tampil di Nextion | Minggu 7 |
| 6 | MQTT + Dashboard | Data muncul di SURGE Dashboard | Minggu 8-9 |
| 7 | Relay + Control Logic | Humidifier auto ON/OFF | Minggu 9-10 |
| 8 | SD Card + Logging | Data tersimpan offline | Minggu 10 |
| 9 | Notifikasi Telegram | Alert terkirim saat anomali | Minggu 11 |
| 10 | Enclosure selesai | Module wall-mount siap pasang | Minggu 11 |
| 11 | Instalasi di lab | Terpasang di ruangan lab kalibrasi | Minggu 12 |
| 12 | Pengujian & Validasi | Data pengujian lengkap | Minggu 12-14 |
| 13 | Penulisan laporan | Draft skripsi selesai | Minggu 14-16 |
| 14 | Sidang | Presentasi & demo | Minggu 17+ |

---

## 3. Workflow Data — Dari Sensor ke Dashboard

```
┌────────────┐    Modbus RTU     ┌──────────┐     JSON/MQTT      ┌──────────────┐
│  Sensor    │   Request/Reply   │  ESP32   │    Publish          │  Mosquitto   │
│  SHT30     ├──────────────────►│  Gateway ├────────────────────►│  MQTT Broker │
│  RS485     │◄──────────────────┤          │                     │              │
└────────────┘   01 03 00 00     └────┬─────┘                     └──────┬───────┘
                 00 02 C4 0B          │                                  │
                 (Read Holding        │                           ┌──────▼───────┐
                  Register)           │                           │    SURGE     │
                                      │                           │  Dashboard   │
                                 ┌────▼─────┐                     │              │
                                 │ SD Card  │                     │ Subscribe:   │
                                 │ CSV Log  │                     │ lab-kalibrasi│
                                 │          │                     │ /sensor/#    │
                                 │ Format:  │                     └──────────────┘
                                 │ timestamp│
                                 │ temp     │
                                 │ humidity │
                                 │ relay    │
                                 └──────────┘

CSV Format (SD Card):
────────────────────────────────────────────────────────
datetime,temperature,humidity,relay_state,alarm,mode
2026-04-14 10:30:00,23.5,52.3,OFF,NORMAL,AUTO
2026-04-14 10:31:00,23.4,51.8,OFF,NORMAL,AUTO
2026-04-14 10:32:00,23.6,44.2,ON,WARNING,AUTO
────────────────────────────────────────────────────────
```

---

## 4. Workflow Notifikasi Telegram

```
┌──────────────────────────────────────────────────────────────┐
│                    ALARM DECISION TREE                       │
│                                                              │
│  Pembacaan Sensor                                            │
│       │                                                      │
│  ┌────▼──────────────────────┐                               │
│  │ Temp < 19°C OR Temp > 25°C│──► CRITICAL (Suhu)           │
│  └────┬──────────────────────┘    → Telegram + Buzzer        │
│       │ Tidak                     → LED Merah                │
│  ┌────▼──────────────────────┐                               │
│  │ Hum < 40% OR Hum > 60%   │──► CRITICAL (Kelembaban)     │
│  └────┬──────────────────────┘    → Telegram + Buzzer        │
│       │ Tidak                     → LED Merah                │
│  ┌────▼──────────────────────┐                               │
│  │ Hum < 45% OR Hum > 55%   │──► WARNING                   │
│  └────┬──────────────────────┘    → Telegram (silent)        │
│       │ Tidak                     → LED Kuning               │
│  ┌────▼──────────────────────┐                               │
│  │ NORMAL                    │──► OK                        │
│  └───────────────────────────┘    → LED Hijau                │
│                                                              │
└──────────────────────────────────────────────────────────────┘

Telegram Message Format:
────────────────────────────────────
⚠️ ALERT — Lab Kalibrasi
─────────────────────────
Status  : WARNING
Param   : Kelembaban Rendah
Value   : 43.2% RH
Batas   : 45% - 55% RH
Waktu   : 2026-04-14 10:32:15 WIB
Relay   : ON (Humidifier aktif)
─────────────────────────
Mode    : AUTO
Uptime  : 15d 6h 23m
────────────────────────────────────
```

---

## 5. Git Workflow (Version Control)

### Branch Strategy

```
main ─────────────────────────────────────────────────────►
  │                                          ▲
  ├── develop ──────────────────────────────┤
  │     │                          ▲        │
  │     ├── feature/sensor-modbus ─┤        │
  │     ├── feature/mqtt-client ───┤        │
  │     ├── feature/hmi-display ───┤        │
  │     ├── feature/relay-control ─┤        │
  │     ├── feature/sd-logging ────┤        │
  │     ├── feature/telegram-bot ──┤        │
  │     └── feature/dashboard ─────┘        │
  │                                         │
  └── docs/skripsi ─────────────────────────┘
```

### Commit Convention

```
feat: add Modbus RTU sensor reading
fix: resolve WiFi reconnection loop
docs: update architecture diagram
refactor: separate control logic into task
test: add threshold boundary test
chore: update pin mapping constants
```
