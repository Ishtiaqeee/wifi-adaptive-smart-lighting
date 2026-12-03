<h1 align="center">Wi-Fi Enabled Adaptive Smart Lighting<br>and Energy Audit System</h1>

<p align="center">
<b>EEE 300: Project</b> · Department of EEE, Metropolitan University, Sylhet · 2026<br>
<a href="https://ishtiaqeee.github.io/wifi-adaptive-smart-lighting/"><b>▶ Try the simulation</b></a> ·
<a href="reports/EEE300_Project_Report.pdf">Report (PDF)</a> ·
<a href="reports/EEE300_Project_Proposal.pdf">Proposal (PDF)</a>
</p>

<p align="center"><img src="media/prototype.jpeg" width="680" alt="Assembled prototype"></p>

> **In one sentence:** a ~BDT 500 controller that measures how bright a room already is and dims its own LEDs to match. It reports what it's doing over Wi-Fi in real time.

---

## Contents
1. [The problem](#1-the-problem)
2. [The idea](#2-the-idea)
3. [Step 1 — Proposal](#step-1--proposal)
4. [Step 2 — Simulate before building](#step-2--simulate-before-building)
5. [Step 3 — Build the hardware](#step-3--build-the-hardware)
6. [Step 4 — Calibrate and test](#step-4--calibrate-and-test)
7. [Step 5 — Monitor and log](#step-5--monitor-and-log)
8. [Results at a glance](#results-at-a-glance)
9. [Limitations and next steps](#limitations-and-next-steps)
10. [Repository map](#repository-map) · [License](#license)

---

## 1. The problem
Most indoor lights are either **fully on or off**. A classroom with sunlight pouring in still burns its lamps at full power. Simple automatic lights only switch ON/OFF, and none of them tell you how much energy they used or saved.

## 2. The idea
Measure ambient light continuously and set the LED brightness **in proportion**. Bright room → dim LEDs. Dark room → full LEDs. In between → a smooth ramp. Then put a dashboard and a cloud log on top so every decision is visible.

```mermaid
flowchart LR
  A[Ambient light] --> B[LDR divider]
  B --> C[ESP8266 ADC]
  C --> D{Mode logic}
  D --> E[PWM 1 kHz]
  E --> F[BC547 driver]
  F --> G[White LED array]
  D -.-> H[Wi-Fi dashboard<br>192.168.4.1]
  D -.-> I[ThingSpeak cloud]
```

---

## Step 1 — Proposal
The design was first written up as a formal proposal:
- component selection and circuit calculations
- a bill of materials within **BDT 300–470**
- a four-week work plan
- a course learning outcome (CLO) compliance matrix

📄 [Read the proposal](reports/EEE300_Project_Proposal.pdf)

## Step 2 — Simulate before building
Before soldering anything, the control logic was modelled in a browser-based simulation built from the proposal parameters. It answered one question: *will the modes switch cleanly, and will brightness change smoothly between them?*

<p align="center">
<img src="media/simulation_characteristic.png" width="49%" alt="Simulated control characteristic">
<img src="media/simulation_timerecord.png" width="49%" alt="Simulated time record">
</p>
<p align="center"><em>Left: duty cycle versus light level, coloured by mode. Right: response to a sequence of lighting scenarios.</em></p>

▶ **[Open the simulation](https://ishtiaqeee.github.io/wifi-adaptive-smart-lighting/)**: drag the light level, toggle manual override, watch the PWM waveform, and export a log.

## Step 3 — Build the hardware
The prototype was assembled on veroboard around a **NodeMCU V3 (ESP8266)**:
- an LDR in a 10 kΩ divider on A0;
- a BC547 transistor switching five white LEDs from D5;
- three status LEDs (blue, yellow, red) and a manual override button.

<p align="center"><img src="media/schematic.png" width="680" alt="Circuit schematic"></p>

<details>
<summary><b>Pin map</b> (click to expand)</summary>

| Pin | Connection |
|---|---|
| A0 | LDR divider midpoint |
| D5 (GPIO14) | PWM → 1 kΩ → BC547 base |
| D0 / D1 / D7 | Blue / Yellow / Red status LEDs |
| D8 (GPIO15) | Manual override button |
| 3.3 V / GND | Sensor and LED supply, common ground |
</details>

## Step 4 — Calibrate and test
The thresholds were set from real readings, by watching the ADC in a lit room, in dimmed light, and with the sensor covered. The final control law:

| Mode | Light level (ADC) | LED duty | Status LED |
|---|---|---|---|
| 🟢 **BRIGHT_MIN** | below 800 | 4 % | Blue |
| 🟡 **DIM_AUTO** | 800 – 969 | 4 → 100 % (linear) | Yellow |
| 🔴 **DARK_FULL** | 970 and above | 100 % | Red |
| 🔵 **MANUAL** | button pressed | 100 % | Red |

**10 out of 10 functional tests passed:**
- sensing and every mode transition;
- manual override on and off;
- the Wi-Fi access point and dashboard;
- ThingSpeak upload and CSV download.

## Step 5 — Monitor and log
The ESP8266 runs its own Wi-Fi network and web dashboard, so no router or internet connection is needed. In parallel, it pushes readings to a ThingSpeak channel every 16 s for long-term logging.

<p align="center"><img src="media/device_reading_dim.png" width="760" alt="Recorded device reading in DIM_AUTO mode"></p>
<p align="center"><em>Recorded device reading in DIM_AUTO mode (ADC 859, 37.2 % duty). The operating point sits on the designed control curve.</em></p>

<details>
<summary><b>ThingSpeak cloud channel</b> (click to expand)</summary>
<p align="center"><img src="media/thingspeak_overview.png" width="680" alt="ThingSpeak channel"></p>
</details>

---

## Results at a glance

| | Light level (ADC) | LED duty | Estimated saving* |
|---|---|---|---|
| Bright room | 583 | 3.9 % | **96 %** |
| Partly lit | 859 | 37.2 % | **70 %** (session average) |
| Dark | 977 | 100 % | 0 % |

- The measured duty matches the designed control law to within 0.1 %: ADC 859 gave 37.2 % measured against 37.3 % predicted.
- The whole system costs **under BDT 500**.

<sub>*Saving is estimated from the commanded PWM duty relative to always-on full brightness. It is not a direct electrical measurement.</sub>

## Limitations and next steps
| Limitation | Planned improvement |
|---|---|
| Energy saving is estimated | Measure real current with an INA219 sensor |
| An LDR gives relative light only | Calibrated lux sensor (BH1750) |
| Thresholds are fixed per room | Automatic threshold learning from logged data |
| LED demonstrator only | TRIAC/SSR stage for real room fittings |

Full analysis, derivations, test tables and references are in the [project report](reports/EEE300_Project_Report.pdf).

---

## Repository map
```
├── reports/   Final PDFs: proposal and report
├── docs/      Simulation web page (served by GitHub Pages)
├── latex/     LaTeX sources of both documents, with figures
├── media/     Images used in this README
└── firmware/  ESP8266 source (to be added)
```

<details>
<summary><b>Rebuilding the PDFs</b></summary>

Both documents compile with **pdfLaTeX**, on Overleaf or with TeX Live or MiKTeX. Run the compiler twice so the table of contents is filled in:
```bash
cd latex/report   && pdflatex report.tex   && pdflatex report.tex
cd latex/proposal && pdflatex proposal.tex && pdflatex proposal.tex
```
</details>

## Author
**Ishtiaq Ahmed**, B.Sc. in Electrical and Electronic Engineering, Metropolitan University, Sylhet
Supervised by Ahmed Istiakur Rahman, Lecturer (Senior Grade)
[GitHub](https://github.com/Ishtiaqeee) · [LinkedIn](https://linkedin.com/in/ishtiaqmueee)

## License
© 2026 Ishtiaq Ahmed. This repository uses two licenses; see [LICENSE](LICENSE).

| Content | License | In short |
|---|---|---|
| Reports, figures, photographs, LaTeX sources, this README | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | You may share them with credit. No commercial use. No modified versions. |
| Simulation code (`docs/`) and firmware (`firmware/`) | [MIT](LICENSE) | You may reuse and modify the code if the copyright notice is kept. |

If you reference this work, please cite: *I. Ahmed, "Wi-Fi Enabled Adaptive Smart Lighting and Energy Audit System Using ESP8266," EEE 300 Project Report, Metropolitan University, Sylhet, 2026.*
