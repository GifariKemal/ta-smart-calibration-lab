# Wiring Diagram & Pin Mapping
## Smart Environment Monitoring & Control — Lab Kalibrasi

---

## 1. Wiring Overview

```
                              ┌─────────────────────────┐
                              │       ESP32 DevKit       │
                              │                         │
 ┌──────────────┐  RS485 A/B  │  ┌───────────────────┐  │
 │ SHT30 Sensor ├────────────►├──┤ MAX485 Module     │  │
 │ (4-wire)     │             │  │ DI ← GPIO17 (TX2) │  │
 │              │             │  │ RO → GPIO16 (RX2) │  │
 │ VCC (5-24V)──┤             │  │ DE/RE ← GPIO4     │  │
 │ GND ─────────┤             │  └───────────────────┘  │
 │ A+ ──────────┤             │                         │
 │ B- ──────────┤             │                         │
 └──────────────┘             │                         │
                              │                         │
 ┌──────────────┐   UART      │                         │
 │ Nextion HMI  ├────────────►├── GPIO27 (TX) → RX     │
 │              │             │── GPIO26 (RX) ← TX     │
 │ VCC (5V) ────┤             │                         │
 │ GND ─────────┤             │                         │
 └──────────────┘             │                         │
                              │  ┌───────────────────┐  │
 ┌──────────────┐   SPI       │  │ W5500 Ethernet    │  │
 │ Network      ├────────────►├──┤ MOSI ← GPIO23    │  │
 │ Switch/Router│  RJ45       │  │ MISO → GPIO19    │  │
 └──────────────┘             │  │ SCK  ← GPIO18    │  │
                              │  │ CS   ← GPIO5     │  │
                              │  └───────────────────┘  │
                              │                         │
                              │  ┌───────────────────┐  │
                              │  │ SD Card Module    │  │
                              │  │ MOSI ← GPIO13    │  │
                              │  │ MISO → GPIO12    │  │
                              │  │ SCK  ← GPIO14    │  │
                              │  │ CS   ← GPIO15    │  │
                              │  └───────────────────┘  │
                              │                         │
                              │  ┌───────────────────┐  │
                              │  │ RTC DS3231        │  │
                              │  │ SDA ↔ GPIO21     │  │
                              │  │ SCL ↔ GPIO22     │  │
                              │  └───────────────────┘  │
                              │                         │
 ┌──────────────┐  GPIO       │                         │
 │ Relay 30A    ├◄────────────├── GPIO25 → IN (Relay)  │
 │              │             │                         │
 │ COM ─── AC L │             │                         │
 │ NO ──── Hum. │             │                         │
 └──────────────┘             │                         │
                              │── GPIO33 → Buzzer       │
 ┌──────────────┐             │── GPIO32 → LED Green    │
 │ PSU 12V/5V   ├─── VIN ────├── GPIO34 → LED Yellow   │
 │ AC 220V IN   │    GND ────├── GPIO35 → LED Red      │
 └──────────────┘             │                         │
                              └─────────────────────────┘
```

---

## 2. Wiring Detail per Modul

### 2.1 Sensor RS485 (SHT30) ↔ MAX485 ↔ ESP32

```
  SHT30 RS485 Sensor          MAX485 Module             ESP32
  ┌──────────┐                ┌──────────┐             ┌──────────┐
  │ VCC (Red)├── 5-24V DC     │ VCC      ├── 5V       │          │
  │ GND (Blk)├── GND          │ GND      ├── GND      │          │
  │ A+ (Yel) ├────────────────┤ A        │             │          │
  │ B- (Wht) ├────────────────┤ B        │             │          │
  └──────────┘                │          │             │          │
                              │ RO ──────┼────────────►│ GPIO16   │
                              │ DI ◄─────┼─────────────┤ GPIO17   │
                              │ DE ──┐   │             │          │
                              │ RE ──┘───┼─────────────┤ GPIO4    │
                              └──────────┘             └──────────┘

  Catatan: DE dan RE di-jumper (hubung singkat) lalu disambung ke GPIO4
  - GPIO4 HIGH = Transmit mode (kirim command)
  - GPIO4 LOW  = Receive mode (terima response)
```

### 2.2 Nextion HMI ↔ ESP32

```
  Nextion HMI                  ESP32
  ┌──────────┐                ┌──────────┐
  │ VCC (Red)├── 5V           │          │
  │ GND (Blk)├── GND          │          │
  │ TX (Yel) ├───────────────►│ GPIO26   │  (Nextion TX → ESP32 RX)
  │ RX (Blu) │◄───────────────┤ GPIO27   │  (ESP32 TX → Nextion RX)
  └──────────┘                └──────────┘

  Catatan: Gunakan Software Serial atau HardwareSerial jika UART2
  sudah dipakai untuk RS485. Baud rate: 9600 (default Nextion).
```

### 2.3 Relay 30A — Wiring AC Humidifier

```
                    ┌────────────────────────────────┐
                    │         RELAY MODULE 30A       │
                    │                                │
  ESP32 GPIO25 ────►│ IN (Signal)                   │
  ESP32 5V ────────►│ VCC                           │
  ESP32 GND ───────►│ GND                           │
                    │                                │
                    │      ┌─────┐                   │
  AC LINE (L) ─────►│ COM──┤Relay├──NO ─────────────►│──► Humidifier L
                    │      └─────┘                   │
                    └────────────────────────────────┘
  
  AC NEUTRAL (N) ──────────────────────────────────────► Humidifier N
  AC GROUND (PE) ──────────────────────────────────────► Humidifier PE

  ⚠️  PERHATIAN KESELAMATAN:
  ─────────────────────────────────────────────────
  • Pastikan relay memiliki OPTOCOUPLER untuk isolasi
  • Gunakan kabel AC dengan rating yang sesuai (min 2.5mm²)
  • Pasang FUSE 30A pada jalur AC humidifier
  • Hubungkan GROUND (PE) ke grounding gedung
  • JANGAN menyentuh terminal AC saat energized
  • Gunakan terminal block yang rated untuk AC
  ─────────────────────────────────────────────────
```

### 2.4 W5500 Ethernet Module ↔ ESP32

```
  W5500 Module                 ESP32
  ┌──────────┐                ┌──────────┐
  │ 3V3/5V   ├── 3.3V        │          │
  │ GND      ├── GND          │          │
  │ MOSI     │◄───────────────┤ GPIO23   │
  │ MISO     ├───────────────►│ GPIO19   │
  │ SCLK     │◄───────────────┤ GPIO18   │
  │ CS (SCS) │◄───────────────┤ GPIO5    │
  │ RST      │◄───────────────┤ EN / 3V3 │  (atau GPIO tertentu)
  │ INT      ├───────────────►│ GPIO2    │  (opsional, interrupt)
  └──────────┘                └──────────┘
```

### 2.5 SD Card Module + RTC DS3231 ↔ ESP32

```
  SD Card Module (HSPI)        ESP32          RTC DS3231 (I2C)
  ┌──────────┐                ┌──────────┐   ┌──────────┐
  │ VCC      ├── 3.3V        │          │   │ VCC      ├── 3.3V
  │ GND      ├── GND          │          │   │ GND      ├── GND
  │ MOSI     │◄───────────────┤ GPIO13   │   │ SDA      ├──►│ GPIO21
  │ MISO     ├───────────────►│ GPIO12   │   │ SCL      ├──►│ GPIO22
  │ SCK      │◄───────────────┤ GPIO14   │   └──────────┘
  │ CS       │◄───────────────┤ GPIO15   │
  └──────────┘                └──────────┘

  Catatan: SD Card menggunakan HSPI (bukan VSPI) karena VSPI
  sudah dipakai oleh W5500 Ethernet module.
```

### 2.6 LED Indicator & Buzzer

```
  ESP32                    Komponen

  GPIO32 ──► R 220Ω ──► LED Hijau  ──► GND    (NORMAL)
  GPIO34 ──► R 220Ω ──► LED Kuning ──► GND    (WARNING)
  GPIO35 ──► R 220Ω ──► LED Merah  ──► GND    (CRITICAL)
  GPIO33 ──► Active Buzzer (+)     ──► GND    (ALARM)

  Catatan: Jika buzzer butuh arus > 20mA, gunakan transistor
  NPN (2N2222) sebagai driver:

  GPIO33 ──► R 1KΩ ──► Base (2N2222)
                       Collector ──► Buzzer (+) ──► 5V
                       Emitter  ──► GND
```

---

## 3. Skematik Power Distribution

```
  AC 220V Mains
       │
       ├──► Fuse 5A ──► PSU 12V/2A ──► Buck Converter ──► 5V Rail
       │                    │                                 │
       │                    │                                 ├── ESP32 (VIN)
       │                    │                                 ├── Nextion HMI
       │                    │                                 ├── MAX485
       │                    │                                 ├── Relay VCC
       │                    │                                 └── Buzzer
       │                    │
       │                    └── 12V Rail (jika Nextion butuh 12V)
       │
       └──► Fuse 30A ──► Relay COM ──► (NO) ──► Humidifier
                                                    │
                              Neutral ──────────────┤
                              Ground  ──────────────┘

  3.3V Rail (dari ESP32 onboard regulator):
       ├── W5500 Ethernet
       ├── SD Card Module
       ├── RTC DS3231
       └── LED (via resistor)
```

---

## 4. Checklist Wiring

- [ ] Semua koneksi GND terhubung (common ground)
- [ ] Sensor RS485 A/B tidak terbalik
- [ ] MAX485 DE/RE sudah di-jumper dan ke GPIO4
- [ ] Nextion TX → ESP32 RX (cross-over)
- [ ] W5500 CS di GPIO5 (default VSPI)
- [ ] SD Card CS di GPIO15 (HSPI, terpisah dari W5500)
- [ ] RTC DS3231 I2C pull-up sudah ada (biasanya on-module)
- [ ] Relay menggunakan optocoupler isolation
- [ ] Fuse terpasang di jalur AC
- [ ] Ground/PE terhubung ke grounding gedung
- [ ] Semua kabel AC menggunakan terminal block (bukan solder)
- [ ] Heat shrink tube pada semua sambungan AC
