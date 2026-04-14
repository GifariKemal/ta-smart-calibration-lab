# Daftar Komponen / Bill of Materials (BOM)
## Smart Environment Monitoring & Control — Lab Kalibrasi

> **Catatan**: Harga bersifat estimasi berdasarkan marketplace Indonesia (Tokopedia, Shopee, Bukalapak) per April 2026. Harga dapat bervariasi tergantung seller dan ketersediaan stok.

---

## 1. Komponen Utama

| No | Komponen | Spesifikasi | Qty | Harga Satuan (IDR) | Total (IDR) | Sumber |
|----|----------|-------------|-----|---------------------|-------------|--------|
| 1 | ESP32-WROOM-32 DevKit | 38 pin, dual-core, WiFi+BT, 4MB Flash | 1 | 65.000 | 65.000 | Tokopedia |
| 2 | Sensor Suhu & Kelembaban RS485 | SHT30 / SHT20, Modbus RTU, ±0.3°C, ±2% RH, probe stainless | 1 | 150.000 – 250.000 | 200.000 | Tokopedia / AliExpress |
| 3 | Nextion HMI Display | 3.5" NX4832T035 atau 4.3" NX4827T043, UART, Touchscreen | 1 | 280.000 – 450.000 | 350.000 | Tokopedia / AliExpress |
| 4 | Relay Module 30A | 1-channel, 5V trigger, optocoupler isolated, AC 250V/30A | 1 | 35.000 – 55.000 | 45.000 | Tokopedia |
| 5 | W5500 Ethernet Module | SPI interface, 10/100 Mbps, 3.3V/5V | 1 | 45.000 – 75.000 | 60.000 | Tokopedia |
| 6 | MAX485 TTL to RS485 Module | Half-duplex, 5V, DE/RE auto atau manual | 1 | 8.000 – 15.000 | 12.000 | Tokopedia |
| 7 | RTC Module DS3231 | I2C, ±2ppm accuracy, battery backup CR2032 | 1 | 15.000 – 25.000 | 20.000 | Tokopedia |
| 8 | Micro SD Card Module | SPI interface, 3.3V/5V, support FAT32 | 1 | 8.000 – 15.000 | 10.000 | Tokopedia |
| 9 | Micro SD Card | 16GB / 32GB, Class 10 | 1 | 35.000 – 55.000 | 45.000 | Tokopedia |

**Subtotal Komponen Utama: ~Rp 807.000**

---

## 2. Komponen Pendukung

| No | Komponen | Spesifikasi | Qty | Harga Satuan (IDR) | Total (IDR) |
|----|----------|-------------|-----|---------------------|-------------|
| 10 | Active Buzzer Module | 5V, 85dB | 1 | 5.000 | 5.000 |
| 11 | LED 5mm (Hijau) | 3V, 20mA | 2 | 500 | 1.000 |
| 12 | LED 5mm (Kuning) | 3V, 20mA | 2 | 500 | 1.000 |
| 13 | LED 5mm (Merah) | 3V, 20mA | 2 | 500 | 1.000 |
| 14 | Resistor 220Ω | 1/4W, untuk LED | 6 | 200 | 1.200 |
| 15 | Resistor 10KΩ | 1/4W, pull-up/pull-down | 4 | 200 | 800 |
| 16 | Kapasitor 100µF | Electrolytic, bypass PSU | 2 | 500 | 1.000 |
| 17 | Kapasitor 100nF | Ceramic, decoupling | 4 | 300 | 1.200 |
| 18 | Terminal Block 2-pin | Screw terminal, PCB mount | 6 | 2.000 | 12.000 |
| 19 | Terminal Block 3-pin | Screw terminal, PCB mount | 2 | 3.000 | 6.000 |
| 20 | Konektor RJ45 Female | Panel mount, untuk Ethernet | 1 | 8.000 | 8.000 |
| 21 | Push Button | Reset / Mode select | 2 | 2.000 | 4.000 |

**Subtotal Komponen Pendukung: ~Rp 42.200**

---

## 3. Power Supply & Kelistrikan

| No | Komponen | Spesifikasi | Qty | Harga Satuan (IDR) | Total (IDR) |
|----|----------|-------------|-----|---------------------|-------------|
| 22 | Power Supply AC-DC | Input 220V AC, Output 12V/2A (or 5V/3A), enclosed | 1 | 35.000 – 55.000 | 45.000 |
| 23 | Buck Converter DC-DC | 12V → 5V, 3A, LM2596 module | 1 | 12.000 | 12.000 |
| 24 | Fuse Holder + Fuse 5A | Panel mount, untuk jalur AC modul | 1 | 8.000 | 8.000 |
| 25 | Fuse Holder + Fuse 30A | Panel mount, untuk jalur AC humidifier | 1 | 12.000 | 12.000 |
| 26 | Kabel Power AC (SNI) | 3x1.5mm², 2 meter | 1 | 15.000 | 15.000 |
| 27 | Kabel RS485 | Twisted pair shielded, 2 meter | 1 | 15.000 | 15.000 |
| 28 | Kabel UTP Cat5e | Untuk Ethernet, 2 meter + RJ45 | 1 | 10.000 | 10.000 |
| 29 | Kabel Jumper Dupont | Male-Male, Male-Female, Female-Female set | 1 set | 15.000 | 15.000 |
| 30 | Heat Shrink Tube | Assorted sizes | 1 set | 10.000 | 10.000 |

**Subtotal Power & Kelistrikan: ~Rp 142.000**

---

## 4. Enclosure & Mekanik

| No | Komponen | Spesifikasi | Qty | Harga Satuan (IDR) | Total (IDR) |
|----|----------|-------------|-----|---------------------|-------------|
| 31 | Enclosure Box ABS | 250x200x100mm, IP54, wall mount | 1 | 65.000 – 120.000 | 90.000 |
| 32 | PCB Prototype / Perfboard | 10x15cm, double-sided | 1 | 15.000 | 15.000 |
| 33 | Spacer / Standoff M3 | Nylon, male-female, set | 1 set | 10.000 | 10.000 |
| 34 | Baut & Mur M3 | Stainless, assorted | 1 set | 8.000 | 8.000 |
| 35 | Cable Gland PG9 | Untuk kabel masuk enclosure | 3 | 5.000 | 15.000 |
| 36 | DIN Rail 35mm | Aluminium, 20cm (opsional) | 1 | 12.000 | 12.000 |
| 37 | Wall Mounting Bracket | L-bracket stainless + fisher | 2 | 5.000 | 10.000 |
| 38 | Label Sticker | Custom print, panel depan | 1 | 15.000 | 15.000 |
| 39 | Ventilation Grill | 40x40mm, IP-rated (opsional) | 2 | 5.000 | 10.000 |

**Subtotal Enclosure & Mekanik: ~Rp 185.000**

---

## 5. Software & Tools (Tidak Berbayar)

| No | Item | Keterangan | Biaya |
|----|------|------------|-------|
| 40 | Arduino IDE / PlatformIO | Free, open source | Rp 0 |
| 41 | Nextion Editor | Free (Nextion official) | Rp 0 |
| 42 | Mosquitto MQTT Broker | Free, open source | Rp 0 |
| 43 | SURGE Dashboard | Sesuai paket yang digunakan | * |
| 44 | Telegram Bot API | Free | Rp 0 |
| 45 | Fritzing / KiCad | Desain skematik (free/open source) | Rp 0 |

---

## 6. Opsional / Rekomendasi

| No | Komponen | Spesifikasi | Qty | Harga Satuan (IDR) | Total (IDR) | Keterangan |
|----|----------|-------------|-----|---------------------|-------------|------------|
| 46 | UPS Mini 12V | Battery backup, 2000mAh+ | 1 | 85.000 – 150.000 | 120.000 | Agar tetap logging saat mati lampu |
| 47 | Sensor tambahan (multi-zone) | SHT30 RS485 unit ke-2 | 1 | 200.000 | 200.000 | Jika lab memiliki >1 zona |
| 48 | Custom PCB | JLCPCB / PCBWay, 5 pcs | 1 lot | 80.000 – 150.000 | 100.000 | Lebih rapi dari perfboard |
| 49 | 3D Print Enclosure | PLA/PETG, custom design | 1 | 50.000 – 150.000 | 100.000 | Alternatif ABS box |
| 50 | Kabel Ethernet Shielded | Cat6 STP, 5 meter | 1 | 25.000 | 25.000 | Jika jarak ke switch jauh |

**Subtotal Opsional: ~Rp 545.000**

---

## Rekapitulasi Biaya

| Kategori | Estimasi Biaya (IDR) |
|----------|---------------------|
| Komponen Utama | Rp 807.000 |
| Komponen Pendukung | Rp 42.200 |
| Power & Kelistrikan | Rp 142.000 |
| Enclosure & Mekanik | Rp 185.000 |
| Software | Rp 0 (open source) |
| **TOTAL (Wajib)** | **Rp 1.176.200** |
| | |
| Opsional | Rp 545.000 |
| **TOTAL (dengan Opsional)** | **Rp 1.721.200** |

---

## Catatan Penting

1. **Sensor RS485**: Pastikan pilih sensor yang sudah terkalibrasi dari pabrik dengan sertifikat, atau bisa dikalibrasi ulang di laboratorium kalibrasi tempat kerja.

2. **Relay 30A**: Pastikan rating relay sesuai dengan arus humidifier. Jika humidifier > 2000W, pertimbangkan menggunakan **kontaktor** (magnetic contactor) yang di-trigger oleh relay.

3. **Nextion HMI**: Tipe **T** (basic) sudah cukup. Tipe **K** (enhanced) lebih mahal tapi punya lebih banyak memori untuk GUI yang lebih kompleks.

4. **Procurement tips**:
   - Beli dari seller lokal untuk garansi dan kecepatan pengiriman
   - Sensor RS485 bisa lebih murah di AliExpress (~Rp 80.000) tapi waktu kirim 2-4 minggu
   - Beli spare 1-2 unit untuk komponen kritis (sensor, ESP32, MAX485)

5. **Budget cadangan**: Siapkan ~20% dari total budget untuk komponen pengganti atau kebutuhan tak terduga. Total budget ideal: **~Rp 1.500.000 – Rp 2.000.000**
