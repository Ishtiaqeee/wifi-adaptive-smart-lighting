# Wi-Fi Enabled Adaptive Smart Lighting and Energy Audit System

**EEE 300: Project** · Department of Electrical and Electronic Engineering, Metropolitan University, Sylhet · 2026

An ESP8266-based adaptive lighting controller. An LDR voltage divider senses ambient light. A NodeMCU V3 smooths the reading and drives a white LED array through a BC547 transistor using 1 kHz PWM, in four modes:

| Mode | Condition | PWM duty | Status LED |
|---|---|---|---|
| BRIGHT_MIN | ADC < 800 | 4 % | Blue |
| DIM_AUTO | 800 ≤ ADC < 970 | 4–100 % (linear) | Yellow |
| DARK_FULL | ADC ≥ 970 | 100 % | Red |
| MANUAL | Push-button override | 100 % | Red |

Monitoring:

- The ESP8266 hosts a dashboard on its own access point at `192.168.4.1`.
- Readings are uploaded to a ThingSpeak cloud channel every 16 s.
- A CSV log is kept in the board's flash memory.

<p align="center"><img src="media/prototype.jpeg" width="640" alt="Assembled veroboard prototype"><br><em>Assembled veroboard prototype</em></p>

## Quick links

| | |
|---|---|
| Project report (PDF) | [reports/EEE300_Project_Report.pdf](reports/EEE300_Project_Report.pdf) |
| Project proposal (PDF) | [reports/EEE300_Project_Proposal.pdf](reports/EEE300_Project_Proposal.pdf) |
| Design-stage simulation (live) | [ishtiaqeee.github.io/wifi-adaptive-smart-lighting](https://ishtiaqeee.github.io/wifi-adaptive-smart-lighting/) |
| Simulation source | [docs/index.html](docs/index.html) |
| LaTeX sources | [latex/](latex/) |

## Repository structure

```
├── reports/   Final PDFs: proposal and report
├── docs/      Design-stage simulation (served by GitHub Pages)
├── latex/
│   ├── proposal/   proposal.tex + logo
│   └── report/     report.tex + all figures
├── media/     Prototype photograph
└── firmware/  ESP8266 Arduino source (to be added)
```

## Design-stage simulation

`docs/index.html` is a single self-contained web page with no dependencies. It was built **before the hardware**, from the proposal parameters, to check the control logic in advance. It models the firmware loop (100 ms):

- ADC averaging
- Mode classification
- Proportional PWM mapping
- EMA energy-saving estimate

It shows:

- the PWM waveform on a simulated oscilloscope
- the operating point on the control characteristic
- a 60 s time record
- an exportable data log

Thresholds can be edited, as in calibration. *Live device* mode reads `/data` from the ESP8266 when the page is opened on the board's network.

To run it offline, download `docs/index.html` and open it in any browser.

## Building the documents

Both documents compile with **pdfLaTeX**, either on Overleaf or locally with TeX Live or MiKTeX:

```bash
cd latex/report   && pdflatex report.tex   && pdflatex report.tex
cd latex/proposal && pdflatex proposal.tex && pdflatex proposal.tex
```

On Overleaf: upload the contents of one folder as a new project, set the compiler to pdfLaTeX, and recompile. Run the compiler twice, so the table of contents and cross-references are filled in.

## Key results

- 10 of 10 functional tests passed: sensing, mode switching, manual override, dashboard, ThingSpeak, CSV.
- The measured duty cycle follows the designed control law, for example ADC 859 → 37.2 % (model: 37.3 %).
- Estimated saving is 96 % in BRIGHT_MIN and 62 % at ADC 861 (DIM_AUTO), relative to always-on operation.

> Energy saving is **estimated from the commanded duty cycle**, not measured electrically. A current sensor (INA219) is planned for direct measurement.

## Planned work

- [ ] Publish firmware (credentials kept in an ignored `secrets.h`)
- [ ] Measure power consumption with an INA219
- [ ] Longer logging runs and automatic threshold calibration

## Author

**Ishtiaq Ahmed**, B.Sc. in EEE, Metropolitan University, Sylhet
[GitHub](https://github.com/Ishtiaqeee) · [LinkedIn](https://linkedin.com/in/ishtiaqmueee)
Supervisor: Ahmed Istiakur Rahman, Lecturer (Senior Grade)

## License

Reports, figures and LaTeX sources: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Simulation and firmware source code: MIT.
