# APHELION · IoT Landslide Early Warning System Hub

> **Proyek Akhir Praktikum Internet of Things (Mr. Liliek Triyono)**
> Program Studi D3 Teknik Informatika, Jurusan Teknik Elektro, Politeknik Negeri Semarang (POLINES)

---

## Ringkasan Proyek
Platform monitoring dan peringatan dini bencana tanah longsor berbasis mikrokontroler **ESP32-D 38-Pin (+ Expansion Shield)**, multi-sensor geoteknik (kemiringan lereng, getaran 20 Hz, dan kelembapan tanah terkalibrasi), Custom 2-Box Enclosure (Box A Panel + Box B Board), **Google Firebase Auth + Realtime Database** (`terra-aphelion-iot`), dan aplikasi mobile Flutter **TERRA** (+ model ML berbasis dataset uji 697 sampel).

* **Jurnal Rujukan:** *Geoscience Frontiers* (Elsevier 2026, Vol. 17, Article 102242) - Scopus Q1
* **Live Dashboard:** [https://unnamedpeople-chin.github.io/aphelion-iot-hub/](https://unnamedpeople-chin.github.io/aphelion-iot-hub/)
* **PRD:** [prd.html](./prd.html) (v1.3, 6 Desember 2026)

---

## Tim Kelompok Aphelion (IK-2B)
1. **Jizdan Yuflikh Rachmat** (3.34.25.1.12) - *Ketua / Firmware ESP32 & Cloud Backend*
2. **Haqqi Raya Syachputra** (3.34.25.1.11) - *Hardware Specialist & Alumni Liaison*
3. **Kafka Nafisa** (3.34.25.1.13) - *Flutter Mobile App, ML & Enclosure Temins*
4. **Anisa Aulia** (3.34.25.1.04) - *Geotechnical Logic, QA & Paper Writer*
5. **Nazriel Farras K.P.S** (3.34.25.1.20) - *Slope Enclosure Mechanic & Media*
6. **Raffael Deannova I.F** (3.34.25.1.22) - *QoS Testing & Scientific Report*

---

## Tech Stack & Pinout Aktual (4 Des 2026)
* **Microcontroller:** ESP32-D 38-Pin + Expansion Shield (`NodeMCU-32S`)
* **Kemiringan & Getaran (Aktif):** ADXL345 (`0x53` via Soft-I2C `GPIO 13/23`, `CS -> 3V3`, 20 Hz, getaran `0.50g / 2.00g`, NVS offset `'c'`); MPU-6050 (`GPIO 21/22`) cadangan
* **Kelembapan Tanah:** Soil Moisture PCB Komparator jalur `AO` via `GPIO 35 (ADC1_CH7)` (kalibrasi `4000 / 1550`; `WASPADA >= 55%`, `BAHAYA >= 78%`)
* **Lingkungan & Display (Box A):** DHT22 (`GPIO 4`, info suhu/kelembapan udara), LCD 16x2 I2C (`0x27`, `GPIO 32/33`, `5V`)
* **Alarm Lokal (Box A):** Active Buzzer 2-Pin (`GPIO 18`) & Tri-State LED Biru (`GPIO 14`), Kuning (`GPIO 26`), Merah (`GPIO 5`)
* **Servo (Opsional):** `GPIO 19` (kontrol servo dihapus sementara di branch produksi 1 Des sambil menunggu keputusan final)
* **Cloud, Auth & App:** Firebase Authentication (`esp32-node01@aphelion-terra.iot` + Google Sign-In; `nafisaakafka2610@gmail.com` Editor) + Firebase RTDB (`auth != null`) + Flutter TERRA (`com.aphelion.terra`) + dataset uji 697 sampel & protokol 7 sesi CSV (`Uji_Sensor_Tanpa_Firebase.ino`)
