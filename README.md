# APHELION · IoT Landslide Early Warning System Hub

> **Proyek Akhir Praktikum Internet of Things (Mr. Liliek Triyono)**
> Program Studi D3 Teknik Informatika, Jurusan Teknik Elektro, Politeknik Negeri Semarang (POLINES)

---

## Ringkasan Proyek
Platform monitoring dan peringatan dini bencana tanah longsor berbasis mikrokontroler **ESP32-D 38-Pin (+ Expansion Shield)**, multi-sensor geoteknik (**ADXL345 +-16g Soft-I2C** dengan filter median 2 dtk & **Soil Moisture AO** zonasi K-Means 1D), Custom 2-Box Enclosure (Box A Panel + Box B Board), **Google Firebase Auth + Realtime Database** (`terra-aphelion-iot`), dan aplikasi mobile Flutter **TERRA** (+ model ML 11 sesi akuarium, 3.856 baris).

* **Jurnal Rujukan:** *Geoscience Frontiers* (Elsevier 2026, Vol. 17, Article 102242) - Scopus Q1
* **Live Dashboard:** [https://unnamedpeople-chin.github.io/aphelion-iot-hub/](https://unnamedpeople-chin.github.io/aphelion-iot-hub/)
* **PRD:** [prd.html](./prd.html) (v1.3, 8 Desember 2026)

---

## Tim Kelompok Aphelion (IK-2B)
1. **Jizdan Yuflikh Rachmat** (3.34.25.1.12) - *Ketua / Firmware ESP32 & Cloud Backend*
2. **Haqqi Raya Syachputra** (3.34.25.1.11) - *Hardware Specialist & Alumni Liaison*
3. **Kafka Nafisa** (3.34.25.1.13) - *Flutter Mobile App, ML & Enclosure Temins*
4. **Anisa Aulia** (3.34.25.1.04) - *Geotechnical Logic, QA & Paper Writer*
5. **Nazriel Farras K.P.S** (3.34.25.1.20) - *Slope Enclosure Mechanic & Media*
6. **Raffael Deannova I.F** (3.34.25.1.22) - *QoS Testing & Scientific Report*

---

## Tech Stack & Pinout Aktual (8 Des 2026)
* **Microcontroller & Firmware:** ESP32-D 38-Pin + Expansion Shield (`NodeMCU-32S`) -> [`APHELION_Production_ESP32.ino`](../Firmware/APHELION_Production_ESP32/APHELION_Production_ESP32.ino)
* **Kemiringan & Getaran (Aktif):** ADXL345 (`0x53` via Soft-I2C `GPIO 13/23`, `CS -> 3V3`, `+-16g FULL_RES`, median 2 dtk: `3 deg WASPADA`, `14 deg Basah / 16 deg Normal BAHAYA`, Hyst `1 deg`, NVS `'c'`); MPU-6050 (`GPIO 21/22`) hanya referensi sudut papan saat riset akuarium
* **Kelembapan Tanah:** Soil Moisture PCB Komparator jalur `AO` via `GPIO 35 (ADC1_CH7)` (K-Means 1D: Basah `< 1809`, Lembap `1809-3368`, Kering `>= 3369 ADC`)
* **Lingkungan & Display (Box A):** DHT22 (`GPIO 4`, info suhu/kelembapan udara), LCD 16x2 I2C (`0x27`, `GPIO 32/33`, `5V`)
* **Alarm Lokal (Box A):** Active Buzzer 2-Pin (`GPIO 18`) & Tri-State LED Biru (`GPIO 14`), Kuning (`GPIO 26`), Merah (`GPIO 5`)
* **Skenario Demo Final:** Papan miring tali kuning di akuarium akrilik tanpa servo & tanpa MPU-6050
* **Cloud, Auth & App:** Firebase Auth (`esp32-node01@aphelion-terra.iot` via HTTPS REST + Keep-Alive TLS `~500 ms` / 2 Hz) + Firebase RTDB UID-locked rules (`esp32-node01` write-only + append-only `/history`) + Flutter TERRA (`com.aphelion.terra`) + ML akuarium `87,5%` akurasi (`0%` false alarm)
