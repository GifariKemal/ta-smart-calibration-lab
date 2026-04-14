# Rencana Pengujian & Validasi
## Smart Environment Monitoring & Control — Lab Kalibrasi

---

## 1. Metode Pengujian

Pengujian menggunakan pendekatan **Black Box Testing** dan **Performance Testing** dengan parameter terukur untuk memvalidasi fungsionalitas dan kinerja sistem.

---

## 2. Skenario Pengujian

### 2.1 Pengujian Sensor (Akurasi & Presisi)

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-S01 | Akurasi suhu | Bandingkan pembacaan sensor RS485 dengan termometer referensi terkalibrasi (5 titik: 18°C, 20°C, 23°C, 25°C, 28°C) | Selisih ≤ ±0.5°C | ±0.5°C dari referensi |
| TC-S02 | Akurasi kelembaban | Bandingkan dengan hygrometer referensi terkalibrasi (5 titik: 30%, 40%, 50%, 60%, 70% RH) | Selisih ≤ ±3% RH | ±3% RH dari referensi |
| TC-S03 | Presisi (repeatability) | 30 kali pembacaan berturut-turut pada kondisi stabil | Standar deviasi ≤ 0.1°C dan ≤ 0.5% RH | SD rendah |
| TC-S04 | Waktu respon sensor | Ubah kondisi lingkungan, ukur waktu sensor merespon | < 5 detik | Respon cepat |
| TC-S05 | Kalibrasi offset | Set offset via HMI, verifikasi koreksi terbaca | Pembacaan terkoreksi sesuai offset | Offset diterapkan |

### 2.2 Pengujian Komunikasi RS485

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-R01 | Modbus RTU read | Kirim Modbus request (Function 03), cek response | Response valid dengan CRC benar | CRC valid |
| TC-R02 | Kabel panjang | Test dengan kabel RS485 sepanjang 5m, 10m, 20m | Data terbaca tanpa error | 0% error rate |
| TC-R03 | Error handling | Cabut kabel sensor, cek handling di ESP32 | ESP32 mendeteksi error, tidak crash | Error logged |

### 2.3 Pengujian Konektivitas

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-C01 | Koneksi WiFi | Hubungkan ke WiFi, publish MQTT | Data terkirim ke broker | Connected |
| TC-C02 | Koneksi Ethernet | Hubungkan via W5500, publish MQTT | Data terkirim ke broker | Connected |
| TC-C03 | Failover WiFi → Ethernet | Matikan WiFi, cek auto-switch ke Ethernet | Switch otomatis < 30 detik | Auto-failover |
| TC-C04 | Failover Ethernet → WiFi | Cabut kabel Ethernet, cek auto-switch ke WiFi | Switch otomatis < 30 detik | Auto-failover |
| TC-C05 | Offline mode | Matikan WiFi dan Ethernet | Data tersimpan ke SD Card, HMI tetap aktif | Logging berlanjut |
| TC-C06 | Reconnection | Putus lalu sambungkan kembali internet | Reconnect otomatis, data resume | Auto-reconnect |
| TC-C07 | Stabilitas 7 hari | Jalankan sistem terus menerus selama 7 hari | Uptime > 98% | Stabil |

### 2.4 Pengujian Kontrol Relay / Humidifier

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-K01 | Mode Auto — ON | Turunkan kelembaban < LOW_THRESHOLD (45%) | Relay ON otomatis | Auto ON |
| TC-K02 | Mode Auto — OFF | Naikkan kelembaban > HIGH_THRESHOLD (55%) | Relay OFF otomatis | Auto OFF |
| TC-K03 | Hysteresis | Kelembaban di dead band (45-55%) | Relay TIDAK berubah state | No hunting |
| TC-K04 | Mode Manual — ON | Kirim command ON dari dashboard | Relay ON | Manual control |
| TC-K05 | Mode Manual — OFF | Kirim command OFF dari dashboard | Relay OFF | Manual control |
| TC-K06 | Mode Switch | Ganti mode Auto → Manual → Schedule | Mode berubah sesuai perintah | Mode switch OK |
| TC-K07 | Relay durasi | Jalankan relay ON selama 1 jam terus menerus | Relay dan humidifier stabil, tidak panas berlebih | Stabil |

### 2.5 Pengujian HMI Nextion

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-H01 | Tampilan data | Cek tampilan suhu dan kelembaban di HMI | Data sesuai dengan pembacaan sensor | Data akurat |
| TC-H02 | Update real-time | Ubah kondisi, cek update HMI | HMI update < 3 detik | Responsif |
| TC-H03 | Kontrol dari HMI | Tekan tombol ON/OFF relay di HMI | Relay merespon sesuai input | Control works |
| TC-H04 | Setting threshold | Ubah threshold via HMI | Threshold berubah dan tersimpan | Setting saved |
| TC-H05 | Indikator status | Cek warna indikator saat Normal/Warning/Critical | Warna sesuai kondisi | Visual correct |

### 2.6 Pengujian Data Logging

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-L01 | SD Card logging | Jalankan 24 jam, cek file CSV di SD Card | Data tersimpan lengkap dengan timestamp | Data complete |
| TC-L02 | Format CSV | Buka file CSV di Excel | Format benar, kolom sesuai | Parseable |
| TC-L03 | Cloud logging | Cek data di SURGE Dashboard, bandingkan dengan SD | Data konsisten | Data match |
| TC-L04 | Data integrity | Bandingkan 100 data point SD vs cloud | Tidak ada data hilang | 0% data loss |

### 2.7 Pengujian Alarm & Notifikasi

| ID | Test Case | Prosedur | Expected Result | Kriteria Lulus |
|----|-----------|----------|-----------------|----------------|
| TC-A01 | Buzzer alarm | Buat kondisi out-of-range | Buzzer berbunyi | Alarm aktif |
| TC-A02 | LED indikator | Normal → Warning → Critical | LED berubah Hijau → Kuning → Merah | LED correct |
| TC-A03 | Telegram alert | Buat kondisi warning | Notifikasi terkirim ke Telegram | Alert received |
| TC-A04 | Alarm recovery | Kembalikan kondisi ke normal | Alarm berhenti, LED kembali hijau | Auto-recovery |
| TC-A05 | Alarm delay | Cek tidak ada false alarm saat fluktuasi sesaat | Alarm hanya trigger setelah kondisi stabil > 30 detik | No false alarm |

---

## 3. Pengujian Performa

### 3.1 Waktu Respon Sistem

Mengukur latensi dari sensor → HMI, sensor → MQTT broker, sensor → dashboard.

| Pengukuran | Target | Metode |
|-----------|--------|--------|
| Sensor → ESP32 (Modbus) | < 500 ms | millis() di firmware |
| ESP32 → HMI (UART) | < 200 ms | millis() di firmware |
| ESP32 → MQTT Broker | < 2 detik | Timestamp comparison |
| MQTT → SURGE Dashboard | < 3 detik | End-to-end timestamp |
| Alarm trigger → Telegram | < 10 detik | Timestamp comparison |

### 3.2 Efisiensi vs Metode Manual

| Parameter | Manual | Sistem IoT | Peningkatan |
|-----------|--------|-----------|-------------|
| Frekuensi pencatatan | 8x/hari (tiap jam kerja) | 17.280x/hari (tiap 5 detik) | ~2.160x lebih sering |
| Waktu pencatatan per entry | ~2 menit | 0 (otomatis) | 100% efisiensi |
| Akurasi data | Tergantung pembaca | Konsisten sensor | Lebih konsisten |
| Respons out-of-range | Saat petugas hadir | Real-time | Respons instan |
| Ketersediaan data historis | Buku catatan manual | Digital (CSV + Cloud) | Searchable, exportable |
| Monitoring luar jam kerja | Tidak ada | 24/7 | Full coverage |

---

## 4. Template Tabel Hasil Pengujian

### Tabel Pengujian Akurasi Suhu

| No | Suhu Referensi (°C) | Pembacaan Sensor (°C) | Selisih (°C) | Status |
|----|---------------------|----------------------|-------------|--------|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |

### Tabel Pengujian Stabilitas 7 Hari

| Hari | Total Jam | Jam Online | Jam Offline | Uptime (%) | Catatan |
|------|-----------|-----------|-------------|-----------|---------|
| 1 | 24 | | | | |
| 2 | 24 | | | | |
| 3 | 24 | | | | |
| 4 | 24 | | | | |
| 5 | 24 | | | | |
| 6 | 24 | | | | |
| 7 | 24 | | | | |
| **Total** | **168** | | | | |

---

## 5. Kriteria Keberhasilan Keseluruhan

| No | Kriteria | Target | Bobot |
|----|----------|--------|-------|
| 1 | Akurasi suhu vs referensi | ± 0.5°C | 20% |
| 2 | Akurasi kelembaban vs referensi | ± 3% RH | 20% |
| 3 | Uptime sistem (7 hari) | > 98% | 15% |
| 4 | Waktu respon end-to-end | < 5 detik | 10% |
| 5 | Kontrol relay (auto) berfungsi | 100% skenario pass | 15% |
| 6 | Data logging lengkap | 0% data loss | 10% |
| 7 | Notifikasi alarm terkirim | 100% alert received | 10% |

**Sistem dinyatakan BERHASIL jika semua kriteria terpenuhi.**
