# Analisis Sistem
## Monitoring & Kontrol Suhu Kelembaban Lab Kalibrasi

---

## 1. Analisis Masalah

### 1.1 Kondisi Eksisting (AS-IS)

| No | Masalah | Dampak | Tingkat Risiko |
|----|---------|--------|----------------|
| 1 | Pencatatan suhu & kelembaban masih **manual** (termohigrometer analog) | Data tidak konsisten, human error tinggi | **Tinggi** |
| 2 | Humidifier dinyalakan/dimatikan secara **manual** oleh petugas | Respons lambat saat kondisi menyimpang, terutama di luar jam kerja | **Tinggi** |
| 3 | Tidak ada sistem **kontrol otomatis** | Kelembaban bisa turun drastis tanpa ada tindakan | **Tinggi** |
| 4 | Tidak ada **monitoring jarak jauh** | Petugas harus ke lokasi untuk cek kondisi | **Sedang** |
| 5 | Alat ukur / instrumentasi tidak terjaga kelembaban optimalnya | Potensi degradasi akurasi alat ukur, umur alat berkurang | **Tinggi** |
| 6 | Tidak ada **audit trail** data digital | Risiko temuan saat audit KAN, sulit membuktikan compliance | **Kritis** |
| 7 | Tidak ada **notifikasi/alarm** saat kondisi out-of-range | Potensi kerusakan instrumen dan hasil kalibrasi tidak valid | **Tinggi** |

### 1.2 Dampak terhadap Akreditasi

Berdasarkan **SNI ISO/IEC 17025:2017 Klausul 6.3** (Fasilitas dan Kondisi Lingkungan):

> *"Laboratorium harus memastikan bahwa kondisi lingkungan tidak membatalkan hasil atau merugikan mutu pengukuran yang diperlukan. Laboratorium harus memantau, mengendalikan dan merekam kondisi lingkungan sesuai dengan spesifikasi, metode, atau prosedur yang relevan."*

**Konsekuensi ketidakpatuhan:**
- Temuan **major** saat audit surveilans KAN
- Potensi **penangguhan atau pencabutan akreditasi**
- Hasil kalibrasi **tidak dapat dipertanggungjawabkan**
- Ketidakpastian pengukuran meningkat

---

## 2. Analisis Kebutuhan

### 2.1 Kebutuhan Fungsional

| ID | Kebutuhan | Prioritas |
|----|-----------|-----------|
| FR-01 | Sistem dapat membaca suhu dan kelembaban secara real-time | **Wajib** |
| FR-02 | Data ditampilkan di display lokal (HMI) | **Wajib** |
| FR-03 | Data dikirim ke cloud dashboard via MQTT | **Wajib** |
| FR-04 | Humidifier dapat dikontrol otomatis berdasarkan threshold | **Wajib** |
| FR-05 | Tersedia mode Manual, Auto, dan Schedule | **Wajib** |
| FR-06 | Hysteresis control untuk mencegah relay hunting | **Wajib** |
| FR-07 | Data logging ke SD Card sebagai backup offline | **Penting** |
| FR-08 | Notifikasi Telegram saat kondisi out-of-range | **Penting** |
| FR-09 | Export data historis (CSV) untuk laporan audit | **Penting** |
| FR-10 | Kalibrasi offset sensor dapat dilakukan via HMI | **Opsional** |
| FR-11 | Dual koneksi WiFi dan Ethernet dengan failover | **Penting** |
| FR-12 | Alarm buzzer lokal saat kondisi kritis | **Penting** |

### 2.2 Kebutuhan Non-Fungsional

| ID | Kebutuhan | Target |
|----|-----------|--------|
| NFR-01 | Waktu respon pembacaan sensor | < 3 detik |
| NFR-02 | Uptime sistem | > 99% |
| NFR-03 | Akurasi sensor suhu | ± 0.3°C |
| NFR-04 | Akurasi sensor kelembaban | ± 2% RH |
| NFR-05 | Resolusi pembacaan suhu | 0.1°C |
| NFR-06 | Resolusi pembacaan kelembaban | 0.1% RH |
| NFR-07 | Kapasitas relay | Minimal 30A untuk humidifier |
| NFR-08 | Data retention (SD Card) | Minimal 1 tahun |
| NFR-09 | Ketahanan enclosure | IP54 (debu & percikan air) |
| NFR-10 | Daya listrik | AC 220V, konsumsi modul < 10W |

---

## 3. Analisis Solusi

### 3.1 Perbandingan dengan Penelitian Terdahulu

| Aspek | Muttaqien (2025) BBSPJIKB | **Sistem Ini** |
|-------|---------------------------|----------------|
| Sensor | DHT11 (±2°C, ±5% RH) | SHT20/30 RS485 (±0.3°C, ±2% RH) |
| Mikrokontroler | NodeMCU ESP8266 | ESP32-WROOM-32 |
| Komunikasi Sensor | Single-wire digital | RS485 Modbus RTU (industrial) |
| Konektivitas | WiFi saja | WiFi + Ethernet (failover) |
| Display | Smartphone (Blynk) | Nextion HMI + Cloud Dashboard |
| Kontrol Humidifier | Tidak ada | **Relay 30A + Auto/Manual/Schedule** |
| Data Logging | Blynk Cloud saja | **SD Card + Cloud (dual backup)** |
| Notifikasi | Tidak ada | **Telegram + Buzzer lokal** |
| Dashboard | Blynk (vendor lock-in) | **SURGE Dashboard (MQTT open)** |
| Standar Referensi | SNI ISO/IEC 17025:2017 | SNI ISO/IEC 17025:2017 |

### 3.2 Keunggulan Sistem yang Diusulkan

1. **Akurasi lebih tinggi** — Sensor RS485 industrial-grade vs DHT11 consumer-grade
2. **Kontrol aktif** — Bukan hanya monitoring, tapi juga pengendalian humidifier otomatis
3. **Redundansi data** — SD Card + Cloud, data tidak hilang saat internet putus
4. **Dual konektivitas** — WiFi + Ethernet memberikan reliabilitas lebih tinggi
5. **Independen dari vendor** — MQTT open protocol, tidak terikat platform tertentu
6. **Local display** — Nextion HMI tetap berfungsi tanpa internet
7. **Audit-ready** — Data logging dengan timestamp RTC untuk kebutuhan audit KAN

### 3.3 Kesesuaian dengan Standar

| Persyaratan SNI ISO/IEC 17025:2017 | Fitur Sistem |
|-------------------------------------|-------------|
| Klausul 6.3: Pemantauan kondisi lingkungan | Monitoring real-time suhu & kelembaban |
| Klausul 6.3: Pengendalian kondisi lingkungan | Kontrol otomatis humidifier |
| Klausul 6.3: Perekaman kondisi lingkungan | Data logging SD Card + Cloud |
| Klausul 7.7: Memastikan validitas hasil | Alert & alarm saat kondisi menyimpang |
| Klausul 8.4: Rekaman teknis | Audit trail dengan timestamp |

---

## 4. Analisis Risiko

| Risiko | Probabilitas | Dampak | Mitigasi |
|--------|-------------|--------|----------|
| WiFi putus | Sedang | Tinggi | Failover ke Ethernet, SD Card logging |
| Sensor rusak | Rendah | Tinggi | Alert saat pembacaan anomali (NaN check) |
| Relay gagal | Rendah | Tinggi | Feedback monitoring (sensor membaca apakah humidifier efektif) |
| Power failure | Sedang | Kritis | UPS / battery backup (rekomendasi) |
| MQTT broker down | Rendah | Sedang | Buffer data di ESP32, retry mechanism |
| SD Card penuh | Rendah | Rendah | Rotasi file otomatis (FIFO), alert saat 80% kapasitas |
| Lonjakan arus | Rendah | Tinggi | Fuse + surge protector pada relay |

---

## 5. Batasan Sistem

1. Sistem dirancang untuk **satu ruangan** laboratorium kalibrasi
2. Sensor yang digunakan adalah **satu unit** sensor suhu & kelembaban RS485
3. Kontrol terbatas pada **satu unit** humidifier via relay
4. Tidak mencakup kontrol **AC / heater** (hanya humidifier)
5. Dashboard menggunakan **SURGE Dashboard** yang sudah tersedia
6. Pengujian dilakukan di lingkungan laboratorium kalibrasi **tempat kerja penulis**
