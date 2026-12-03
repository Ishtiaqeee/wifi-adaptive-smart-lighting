# Wi-Fi Enabled Adaptive Smart Lighting and Energy Audit System

**EEE 300: Project** · Department of Electrical and Electronic Engineering, Metropolitan University, Sylhet · Autumn 2026

An ESP8266-based adaptive lighting controller. An LDR voltage divider senses ambient light. The NodeMCU smooths the reading in firmware (EMA) and drives a white LED array through a BC547 transistor using 1 kHz PWM, in four modes:

- **BRIGHT_MIN:** 4% duty in bright ambient light
- **DIM_AUTO:** proportional dimming between thresholds
- **DARK_FULL:** 100% duty in the dark
- **MANUAL:** 100% duty while the override button is engaged

A web dashboard served by the ESP8266 and a ThingSpeak channel log the ADC reading, duty cycle, mode and estimated energy saving.

**[Open the design-stage simulation →](https://<ishtiaqeee>.github.io/wifi-adaptive-smart-lighting/)**

## Repository contents

| Path | Contents |
|---|---|
| `reports/EEE300_Project_Proposal.pdf` | Project proposal: design rationale, circuit analysis, BOM, work plan, CLO matrix |
| `reports/EEE300_Project_Report.pdf` | Final report: implementation, calibration, test results, data analysis |
| `docs/index.html` | Design-stage simulation built from the proposal before the hardware (GitHub Pages site) |
| `latex/` | LaTeX sources of the proposal and report, with figures |
| `firmware/` | Arduino (ESP8266 core) source. *To be added.* |
| `media/` | Prototype photograph |

## System summary

| Item | Value |
|---|---|
| Controller | NodeMCU V3 ESP8266 (CH340) |
| Sensor | LDR with a 10 kΩ divider from 3.3 V, read on A0 |
| Actuator | BC547 low-side switch driving 5 white LEDs (200 Ω each) from D5/GPIO14 |
| Control law | Below ADC 800: D = 4%. From 800 to 969: D = 4 + 96·(ADC − 800)/170 %. 970 and above: D = 100% |
| Monitoring | Wi-Fi AP dashboard at `192.168.4.1`; ThingSpeak upload every 16 s; `/log.csv` in LittleFS |

## Design-stage simulation

`docs/index.html` is a single self-contained page with no dependencies. It was built **before the hardware**, from the parameters in the project proposal, to check the control logic and PWM response in advance.

It models the proposed firmware loop (100 ms):

- 4-sample ADC averaging behind the RC front-end
- Mode classification at DIM_THRESH = 400 and DARK_THRESH = 850
- The proportional PWM map
- The session energy-saving estimate (EMA, α = 0.02)

Thresholds can be edited, as they would be during calibration. The thresholds and divider actually used in the built prototype are given in the report.

Energy saving is **estimated from commanded duty cycle**, not measured electrically.

## Status and planned work

- [x] Prototype built, calibrated and tested (10/10 functional tests)
- [ ] Publish firmware (credentials removed)
- [ ] Measured power consumption with an INA219 to replace the duty-cycle estimate
- [ ] Longer-duration logging and threshold auto-calibration

## Author

**Ishtiaq Ahmed**, B.Sc. in EEE, Metropolitan University, Sylhet. Supervised by Ahmed Istiakur Rahman, Lecturer (Senior Grade).

## License

Reports and figures: [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). Simulator and firmware source: MIT.
