# SPARSH-X — AI-Enhanced RF Spectrum Monitoring System

*Built for The Cosmic Fest 2026, a national-level Radio Astronomy competition (Nehru Science Centre, judged by ISRO scientists).*

A low-cost RF sentinel that detects electromagnetic interference and wireless activity, built to isolate genuine cosmic radio signals from terrestrial RF noise (WiFi routers, cell towers) during radio telescope observation.

## What it does

- Detects total RF power across 50MHz–3GHz
- Maps 2.4GHz WiFi networks with RSSI
- Classifies signals into 6 real-time classes: CLEAN / RFI / STRONG / PULSED / WIDEBAND / BURST
- Runs AI-driven anomaly detection and short-term RF trend forecasting (linear regression)
- Streams all of this live to a browser dashboard

## Key engineering decision

The original design used an AD8317 logarithmic RF detector, which became unavailable. Instead of stalling, we engineered a discrete analog front-end — a Schottky rectifier (BAT43) + op-amp (LM358) — cutting the front-end cost by ~95% (from ~$20 to ~$0.70), and compensated for the resulting drop in sensitivity with software: variance-based anomaly detection and rate-of-change classification recover most of what the cheaper hardware gives up.

**Signal chain:** `Antenna → BAT43 (RF-to-DC envelope) → LM358 (gain ≈100) → ESP32 ADC → WiFi/HTTP → Dashboard`

## Tech stack

- **Firmware:** ESP32, embedded C/C++ — baseline calibration, threshold detection, WiFi scanning, JSON output over HTTP
- **Dashboard:** HTML/CSS/JS, Chart.js — live polling of `/data`, `/history`, `/wifi` endpoints, real-time charting and classification display

## Repo contents

- `index.html` — the live dashboard (connects to an ESP32 over HTTP; enter the device's local IP to connect)
- `SPARSH-X_Technical_Report.pdf` — full technical writeup: architecture, cost breakdown, classification logic, limitations, and roadmap

## Running the dashboard

Open `index.html` in a browser on the same network as the ESP32, enter the device's IP address, and click **Connect via HTTP**. (ESP32 firmware source not included in this repo — dashboard only.)

## Result

A functional, deployable RF monitoring system at roughly 20% of the cost of a conventional AD8317 + RTL-SDR setup — demonstrating that intelligent software can compensate for simplified hardware.
