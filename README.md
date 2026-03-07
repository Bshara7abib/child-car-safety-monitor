# Child Car Safety Monitor
### מערכת למניעת שכחת ילדים ברכב

> **A life-saving electronics project designed to prevent children from being forgotten in vehicles.**

[![License: CERN-OHL-P v2](https://img.shields.io/badge/License-CERN--OHL--P%20v2-blue.svg)](LICENSE)
[![Platform: Multisim](https://img.shields.io/badge/Platform-Multisim-orange.svg)]()

---

## Problem Statement

Every year, children suffer serious injuries or death after being left unattended in hot, locked vehicles. Cabin temperatures can rise to dangerous levels within minutes, even on mild days. This project addresses that risk with a low-cost, reliable electronic safety system.

![Problem Statement](images/problem-statement.png)

---

## Project Overview

The **Child Car Safety Monitor** is a smart seat-based system that:

- **Detects child occupancy** on the vehicle seat using a pressure/weight sensor.
- **Monitors cabin temperature** in real time using a temperature sensor.
- **Triggers a multi-stage alert** (buzzer alarm) when a child is detected and the temperature exceeds a safe threshold.
- **Alerts parents and guardians** before conditions become life-threatening.

The project was developed as part of an **Electricity and Electronics Lab** course (מעבדת חשמל ואלקטרוניקה).

---

## System Block Diagram

![Block Diagram](images/block-diagram.png)

---

## Circuit Design

The circuit was designed and drafted by hand, then simulated digitally.

![Circuit Sketch Draft](images/circuit-sketch-draft.png)

---

## Simulation (Multisim)

The circuit was simulated using **NI Multisim**. The buzzer alarm stage was verified in simulation to confirm correct triggering behavior under the defined temperature and occupancy conditions.

![Multisim Simulation – Buzzer Stage](images/multisim-simulation-buzzer.jpg)

---

## How It Works

1. **Child Detection** — A pressure sensor under the seat detects when a child (or weight) is present.
2. **Temperature Monitoring** — A temperature sensor continuously reads the cabin air temperature.
3. **Warning Logic (Multi-Stage)**
   - **Stage 1:** Seat is occupied and the cabin temperature crosses the first warning threshold → buzzer activates at low intensity.
   - **Stage 2:** Temperature continues to rise and crosses the critical threshold → buzzer escalates to a continuous loud alarm.
4. **Alert** — The audible alarm continues until the door is opened or the child is removed from the seat.

---

## Demo Video

▶️ Watch the project demo on YouTube:  
**[https://youtu.be/s79Wc2SDM20](https://youtu.be/s79Wc2SDM20)**

---

## Project Report

The full project report (in Hebrew) is included in this repository as a PDF:

📄 [מערכת למניעת שכחת ילדים ברכב – פרויקט מעבדת חשמל ואלקטרוניקה](./מערכת%20למניעת%20שכחת%20ילדים%20ברכב-%20פרויקט%20מעבדת%20חשמל%20ואלקטרוניקה%202.pdf)

---

## Repository Structure

```
child-car-safety-monitor/
├── images/
│   ├── problem-statement.png        # Problem statement slide
│   ├── block-diagram.png            # System block diagram
│   ├── circuit-sketch-draft.png     # Hand-drawn circuit sketch
│   └── multisim-simulation-buzzer.jpg  # Multisim buzzer simulation
├── *.pdf                            # Full project report (Hebrew)
├── LICENSE                          # CERN-OHL-P v2 (Open Hardware)
└── README.md
```

---

## Author

**Bshara Habib**  
Electronics & Electrical Engineering Student  
GitHub: [@Bshara7abib](https://github.com/Bshara7abib)  
YouTube: [@bsharahabib4139](https://www.youtube.com/@bsharahabib4139)

---

## License

This hardware project is licensed under the **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P v2)**.

This means you are free to:
- **Use** the design for any purpose
- **Study** and modify the design
- **Distribute** copies of the original or modified design

See [LICENSE](LICENSE) for the full license text.
