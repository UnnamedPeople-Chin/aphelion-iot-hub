<div align="center">

<a href="https://unnamedpeople-chin.github.io/aphelion-iot-hub/">
  <img src="docs/readme/hero-banner.svg" alt="APHELION IoT Landslide Early Warning System Hub Animated Banner" width="100%" />
</a>

<br />
<br />

<h1>APHELION IoT Hub</h1>

<p><strong>Central Project Portal, Technical PRD v1.3, Hardware Pinout Reference &amp; OTA APK Release Hub for the APHELION Landslide Early Warning System</strong></p>

<p>
  <a href="https://unnamedpeople-chin.github.io/aphelion-iot-hub/">
    <img src="https://img.shields.io/badge/Live_Portal-GitHub_Pages-2563EB?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Portal on GitHub Pages" />
  </a>
  <a href="https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/tag/terra-v1.7.4">
    <img src="https://img.shields.io/badge/TERRA_APK-v1.7.4_(Build_13)-10B981?style=for-the-badge&logo=android&logoColor=white" alt="TERRA Release APK v1.7.4" />
  </a>
  <a href="https://github.com/kfknfs/terra-app">
    <img src="https://img.shields.io/badge/Mobile_Repo-kfknfs%2Fterra--app-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="TERRA Flutter Repository" />
  </a>
  <img src="https://img.shields.io/badge/Hardware-ESP32--D_%2B_ADXL345_%2B_Soil_AO-0F172A?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32 Hardware" />
  <br />
  <img src="https://img.shields.io/badge/Roadmap-30%2F30_Tasks_(100%25)-059669?style=for-the-badge" alt="30 of 30 Tasks Completed" />
  <img src="https://img.shields.io/badge/ML_Benchmark-6_Models_(SGD_88.1%25)-6366F1?style=for-the-badge" alt="ML Benchmark 6 Models" />
  <img src="https://img.shields.io/badge/Live_QoS-2.12_Hz_%C2%B7_0%25_Loss-0D9488?style=for-the-badge" alt="Live QoS 2.12 Hz 0 Percent Loss" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-334155?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p>
  <a href="#executive-summary">Executive Summary</a> &bull;
  <a href="#visual-previews">Visual Previews</a> &bull;
  <a href="#key-features">Key Features</a> &bull;
  <a href="#system-architecture-and-tech-stack">Architecture &amp; Stack</a> &bull;
  <a href="#project-directory-structure">Directory Structure</a> &bull;
  <a href="#getting-started-and-terra-ota-releases">Getting Started &amp; APK</a> &bull;
  <a href="#esp32-pinout-and-calibration-reference">Pinout &amp; Calibration</a> &bull;
  <a href="#team-credits-and-related-resources">Team &amp; Credits</a>
</p>

<sub>Companion Android mobile application repository (Flutter + Kotlin background monitor, 261/261 tests passing): <a href="https://github.com/kfknfs/terra-app">kfknfs/terra-app</a>.</sub>

</div>

---

## Executive Summary

**APHELION IoT Hub** is the public documentation portal, engineering command center, and OTA APK distribution repository for **APHELION** (*IoT-Based Landslide Early Warning System Using ESP32 with Multi-Sensor Slope Monitoring and Mobile Alerts*), developed by **Kelompok Aphelion (IK-2B)**, D3 Teknik Informatika, Politeknik Negeri Semarang (POLINES).

The repository publishes two live static web artifacts on GitHub Pages ([unnamedpeople-chin.github.io/aphelion-iot-hub](https://unnamedpeople-chin.github.io/aphelion-iot-hub/)): an interactive 8-week project timeline & engineering reference (`index.html` with a custom WebGL2 ink-bleed theme transition in `ink-bleed.js`) and a print-calibrated 14-page A4 Product Requirements Document (`prd.html`, v1.3). It also serves as the verified GitHub Releases host for all 11 signed **TERRA** Android APK releases (`v1.1.1` through `v1.7.4`), directly consumed by TERRA's in-app SHA-256 OTA updater in [kfknfs/terra-app](https://github.com/kfknfs/terra-app).

---

## Visual Previews

Captured from the live static portal (`index.html`) and printable specification (`prd.html`) at `1280x800` desktop viewport:

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>Project Hub &amp; 8-Week Roadmap (Light Mode)</b><br /><br />
      <img src="docs/readme/screenshots/portal-roadmap-light.png" alt="APHELION Portal Roadmap and 7/7 Final Deliverables in Light Mode" width="100%" style="border-radius: 12px;" /><br />
      <sub><em>100% completion tracker (30/30 subtasks), 7/7 final deliverable chips, quick shortcuts, and team decision log.</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <b>Project Hub &amp; Sprint Board (Dark Mode)</b><br /><br />
      <img src="docs/readme/screenshots/portal-roadmap-dark.png" alt="APHELION Portal Dark Mode with WebGL2 Ink-Bleed Theme" width="100%" style="border-radius: 12px;" /><br />
      <sub><em>Dark palette paired with custom WebGL2 ink-bleed transitions (ink-bleed.js) and per-PIC sprint filtering.</em></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>End-to-End Architecture &amp; ESP32 Pinout Tab</b><br /><br />
      <img src="docs/readme/screenshots/portal-architecture-pinout.png" alt="APHELION Architecture Pipeline and ESP32-D 38-Pin Wiring Table" width="100%" style="border-radius: 12px;" /><br />
      <sub><em>4-layer telemetry pipeline and exact ESP32-D 38-pin GPIO allocation across Box A (Panel) and Box B (Board).</em></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <b>Printable Technical PRD v1.3 (A4 Sheet Layout)</b><br /><br />
      <img src="docs/readme/screenshots/prd-specification-sheet.png" alt="APHELION Printable A4 PRD v1.3 Specification Document" width="100%" style="border-radius: 12px;" /><br />
      <sub><em>14-page A4 print-calibrated engineering specification covering hardware BOM, ML thresholds, and QoS targets.</em></sub>
    </td>
  </tr>
</table>

---

## Key Features

### Interactive Project Portal & Delivery Tracker (`index.html`)
- **Five-Tab Engineering Workspace**: Organizes the 8-week sprint roadmap (30/30 subtasks, 100% completed), 6-member PIC role matrix, ESP32 pinout schematic, transparent Bill of Materials (`Rp 411.157` total realization vs `Rp 1.500.000` prior alumni baseline), and alumni interview failure analysis.
- **Persistent State & Quick PIC Filtering**: Checklist progress (`aphelion_tasks_state_v15`) and theme preference (`aphelion_theme`) persist via `localStorage`, paired with single-click sprint filtering by team member and direct links to all 7/7 submitted final deliverables (submitted 18 Dec 2026, 10:37 WIB).
- **WebGL2 Ink-Bleed Theme Transition (`ink-bleed.js`)**: Implements a custom fluid dark/light theme wipe using a non-interactive WebGL2 canvas overlay, degrading cleanly to an SVG View Transition filter and respecting `prefers-reduced-motion: reduce`.

### Calibrated Multi-Sensor Hardware & ML Benchmark Documentation
- **Dual-Bus ESP32 Architecture**: Documents the production `ESP32-D 38-Pin` wiring separating `ADXL345` Soft-I2C (`GPIO 13/23`, `+-16g FULL_RES`, 20 Hz sampling, 2 s median filter), `LCD 16x2` hardware I2C (`GPIO 32/33`, 5 V), and resistive soil moisture `AO` on Wi-Fi-safe `GPIO 35 (ADC1_CH7)` inside a custom 2-box enclosure.
- **Aquarium ML Calibration & 6-Model Comparison**: Records the 11-session aquarium dataset (`3,856` rows, 10 valid sessions) and 6-model evaluation including hybrid K-Means 1D + Decision Tree (`87.5%` accuracy, `0/446` false alarms), ExtraTrees (`87.0%`), and SGD (`88.1%`).
- **Live QoS & Safety Audit Results**: Captures verified live telemetry performance at `2.12 Hz` (`~500 ms` Keep-Alive TLS HTTPS REST to Firebase RTDB Singapore) with `0%` packet loss and `5/5` audit checks passing.

### Print-Ready PRD v1.3 & Public TERRA OTA Release Host
- **14-Page A4 Technical Specification (`prd.html`)**: Styled with `@page` A4 rules (`12mm 14mm` margins, exact color printing) so reviewers can print or export to PDF directly from the browser without layout breaks.
- **Public OTA Distribution Channel**: Hosts 11 versioned **TERRA** Android APK releases (`terra-v1.1.1` through `terra-v1.7.4`) consumed by TERRA's in-app updater via Firebase RTDB `/app_update` with HTTPS validation and SHA-256 checksum verification.

---

## System Architecture and Tech Stack

```mermaid
flowchart LR
  SENSORS["Geotechnical Sensors (ADXL345, Soil AO, DHT22)"] -->|"Soft-I2C / ADC1 / Digital"| ESP32["ESP32-D 38-Pin (2-Box Enclosure + Local Alarm)"]
  ESP32 -->|"HTTPS REST ~2.12 Hz (TLS Keep-Alive)"| RTDB["Firebase Auth + RTDB (terra-aphelion-iot SG)"]
  RTDB -->|"Realtime Stream + /history"| TERRA["TERRA Flutter App (Android + Kotlin Service)"]
  TERRA -->|"Context + Weather"| AI["Gemini 3.5 Flash-Lite & Open-Meteo"]
  HUB["aphelion-iot-hub (GitHub Pages + Releases)"] -->|"Portal & PRD v1.3"| USERS["Reviewers, Lecturers & Team"]
  HUB -->|"Signed APK + SHA-256 OTA"| TERRA
```

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Web Portal UI** | Static HTML5, Tailwind CSS CDN, Lucide Icons, `Plus Jakarta Sans` + `JetBrains Mono` | Zero-build static portal with responsive dark/light layout and print rules |
| **Theme Motion** | Custom WebGL2 Shader (`ink-bleed.js`) + SVG View Transitions fallback | Organic ink-bleed dark/light switch with `prefers-reduced-motion` guard |
| **Technical PRD** | Standalone printable HTML5 (`prd.html`, v1.3) | 14-page A4 print-ready engineering & hardware specification |
| **Edge Firmware** | C++ Arduino on `ESP32-D 38-Pin` (`APHELION_Production_ESP32.ino`) | 20 Hz ADXL345 median filter, K-Means 1D soil zonation, LCD/LED/Buzzer alarms |
| **Cloud Backend** | Google Firebase Auth (`esp32-node01`) + Realtime Database (`asia-southeast1`) | UID-locked write-only telemetry stream, append-only `/history`, `/app_update` metadata |
| **Mobile Client** | Flutter `3.47.7` + Kotlin Foreground Service ([kfknfs/terra-app](https://github.com/kfknfs/terra-app)) | Live clinometer, full-screen lock-screen alarms, Geo AI companion, CSV export |
| **Hosting & QA** | GitHub Pages CI/CD, GitHub Releases (11 APKs), `terra-app` **261/261 tests (0 issues)** | Verified static portal deployment and SHA-256 OTA APK distribution |

---

## Project Directory Structure

```text
aphelion-iot-hub/
├── docs/
│   └── readme/
│       ├── hero-banner.svg                      # Pure CSS/SMIL animated SVG hero banner (1200x280)
│       └── screenshots/                         # 4 desktop visual previews (1280x800, Light & Dark)
├── index.html                                   # Interactive 5-tab project portal (Roadmap, PIC, Pinout, BOM, Alumni)
├── ink-bleed.js                                 # WebGL2 ink-bleed dark/light theme transition controller
├── prd.html                                     # Printable 14-page A4 Product Requirements Document (v1.3)
├── LICENSE                                      # MIT License
└── README.md                                    # Hub documentation and TERRA release index
```

---

## Getting Started and TERRA OTA Releases

### Previewing the Portal Locally
No build step or package manager is required. Serve the static files from any local HTTP server (recommended so `ink-bleed.js` WebGL2 transitions run without `file://` CORS restrictions):

```bash
git clone https://github.com/UnnamedPeople-Chin/aphelion-iot-hub.git
cd aphelion-iot-hub
python -m http.server 8080
```

Open `http://localhost:8080/` for the interactive portal or `http://localhost:8080/prd.html` for the printable PRD v1.3 sheet.

### Latest TERRA Android APK Releases (Hosted Here)

| Release | Build | Size | Highlights | Download |
| :--- | :---: | :---: | :--- | :--- |
| **TERRA v1.7.4** *(Latest)* | `13` | `62.30 MiB` | Context-aware Gemini 3.5 Geo AI (active user & Aphelion team knowledge, clean follow-ups) | [APK](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/download/terra-v1.7.4/terra-v1.7.4-release.apk) &bull; [Notes](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/tag/terra-v1.7.4) |
| **TERRA v1.7.3** | `12` | `62.29 MiB` | Gemini 3.5 Flash-Lite activation & sequential multi-step Geo screen annotations | [Notes](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/tag/terra-v1.7.3) |
| **TERRA v1.7.2** | `11` | `62.28 MiB` | Permanent removal of unused GPS/map code matching sealed ESP32 hardware | [Notes](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/tag/terra-v1.7.2) |
| **TERRA v1.7.0** | `9` | `62.3 MiB` | Out-of-app `WASPADA` full-screen lock-screen pop-up & MIUI auto-check | [Notes](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases/tag/terra-v1.7.0) |

**SHA-256 (`terra-v1.7.4-release.apk`)**: `e6f96c43e23d162a2c6a90b897b56956c8ec0b0b08b016d5fbf61c649816d5a4`

Full release archive (`v1.1.1` to `v1.7.4`): [github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases)

---

## ESP32 Pinout and Calibration Reference

| Module | ESP32-D 38-Pin | Bus / Protocol | Enclosure & Operational Rule |
| :--- | :--- | :--- | :--- |
| **ADXL345 (`0x53`)** | `GPIO 13` (SDA), `GPIO 23` (SCL), `CS -> 3V3`, `SDO -> GND` | Soft-I2C (`+-16g FULL_RES`, 20 Hz) | Primary slope & vibration sensor; 2 s median (`>= 3.0°` WASPADA, `>= 14.0°` wet / `>= 16.0°` normal BAHAYA, `1.0°` hysteresis) |
| **Soil Moisture (YL-69/LM393)** | `GPIO 35` (`AO`, `ADC1_CH7`) | Analog 12-bit ADC (Wi-Fi safe) | Box B; K-Means 1D zones: `BASAH < 1809`, `LEMBAP 1809-3368`, `KERING >= 3369 ADC` |
| **DHT22** | `GPIO 4` | Single-bus digital | Box A (Panel); ambient temperature & humidity telemetry (non-alarm) |
| **LCD 16x2 I2C (`0x27`)** | `GPIO 32` (SDA), `GPIO 33` (SCL), `5V VIN` | Hardware I2C Bus 0 | Box A (Panel); displays live status, soil moisture %, tilt angle, and peak-hold vibration |
| **Active Buzzer & Tri-State LED** | Buzzer `GPIO 18`; LED Blue `14`, Yellow `26`, Red `5` | Digital GPIO Output | Box A (Panel); local acoustic and visual alarm synced with firmware state |

---

## Team, Credits and Related Resources

Developed by **Kelompok Aphelion**, Class **IK-2B**, D3 Teknik Informatika, Jurusan Teknik Elektro, **Politeknik Negeri Semarang (POLINES)** for the Semester 3 Internet of Things practical course.

### Development Team (Kelompok Aphelion · IK-2B)

| Member | NIM | Role | Profile |
| :--- | :---: | :--- | :--- |
| **Jizdan Yuflikh Rachmat** | `3.34.25.1.12` | Team Lead, ESP32 Firmware & Cloud Backend | [@UnnamedPeople-Chin](https://github.com/UnnamedPeople-Chin) |
| **Haqqi Raya Syachputra** | `3.34.25.1.11` | Hardware Specialist & Alumni Liaison | Kelompok Aphelion |
| **Kafka Nafisa** | `3.34.25.1.13` | Flutter Mobile App, ML & Enclosure Liaison | [@kfknfs](https://github.com/kfknfs) |
| **Anisa Aulia** | `3.34.25.1.04` | Geotechnical Logic, QA & Paper Writer | Kelompok Aphelion |
| **Nazriel Farras K.P.S** | `3.34.25.1.20` | Slope Enclosure Mechanic & Media | Kelompok Aphelion |
| **Raffael Deannova I.F** | `3.34.25.1.22` | QoS Testing & Scientific Report | Kelompok Aphelion |

**Course Lecturer**: Liliek Triyono, S.T., M.Kom. (D3 Teknik Informatika, Politeknik Negeri Semarang)

### Primary Scientific Reference
> Amirthavarshini, R., Shamil, A. I. M., Raaj, P. S. A., & Kanimozhi, G. (2026). *Harnessing LoRa for real-time landslide monitoring and early alerts in Kerala's terrain*. **Geoscience Frontiers**, 17, 102242. DOI: `10.1016/j.gsf.2025.102242` (Scopus Q1, Open Access).

### Related Resources
- **Live Project Portal**: [unnamedpeople-chin.github.io/aphelion-iot-hub](https://unnamedpeople-chin.github.io/aphelion-iot-hub/)
- **Printable PRD v1.3**: [unnamedpeople-chin.github.io/aphelion-iot-hub/prd.html](https://unnamedpeople-chin.github.io/aphelion-iot-hub/prd.html)
- **TERRA Mobile App Repository**: [github.com/kfknfs/terra-app](https://github.com/kfknfs/terra-app)
- **TERRA APK Release Archive**: [github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases](https://github.com/UnnamedPeople-Chin/aphelion-iot-hub/releases)
- **Figma UI Design System**: [APHELION Flutter UI (LEWS Dashboard)](https://www.figma.com/design/KNT6Fqa95sPCVkk8TjrYeI/APHELION-%E2%80%94-Flutter-UI--LEWS-Dashboard-?node-id=0-1&t=OntekiVigaBswWPx-1)
- **License**: Released under the [MIT License](LICENSE).
