# Variable-Voltage Power Supply — Custom PCB

> Built from scratch in PADS Logic + PADS Layout, etched in-house, complying with engineering codes — a 0–24 V variable-output supply built around an LM317 regulator.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Course](https://img.shields.io/badge/course-ECP455-blue)
![Tool](https://img.shields.io/badge/EDA-PADS%20Logic%20%2B%20Layout-orange)
![Regulator](https://img.shields.io/badge/regulator-LM317-yellow)

A custom variable-voltage power supply, end-to-end: schematic in PADS Logic, board layout in PADS Layout, etched in-house, populated, tested, and documented. Built for **ECP455 — Engineering Codes and Practices** at Seneca Polytechnic, where the deliverable had to comply with engineering codes (CSA / CEC) and document the safety-driven design choices.

---

## What it does

The supply takes a transformer-stepped AC input, full-wave rectifies it through a bridge of diodes, smooths it with a 470 µF reservoir capacitor, regulates to a variable DC output through an **LM317** with a tunable feedback divider, and provides a clean output capacitor for stability. Two 10 µF caps tame the regulator. A pair of resistors with a potentiometer set the output voltage range; LED indicators confirm input/output presence.

```
  AC Input  →  Bridge Rectifier (4× diodes)  →  C1 (470 µF reservoir)
                                                     │
                                                     ▼
                                                 LM317 ──── R1, R2 + POT  →  Vout (0–24 V)
                                                     │            (feedback)
                                                     ▼
                                                 C2 (10 µF) ──→  Output
```

---

## Highlights

- **Designed in PADS Logic + PADS Layout** — schematic capture, ERC, then layout with manual routing, ground-plane management, and design-rule check (DRC)
- **Etched in-house** — generated artwork, transferred to copper-clad, etched in ferric chloride, drilled, populated by hand
- **Complies with engineering codes** — input fusing, transformer isolation, regulator heatsinking, conductor spacing for the working voltage. Documented per the ECP455 deliverable rubric
- **Calibration & test record** — verified output range with a multimeter and load-tested at multiple operating points
- **Real photos of every stage** — schematic in PADS, layout view, etched bare board, populated board

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Schematic** | Mentor Graphics PADS Logic |
| **Layout** | Mentor Graphics PADS Layout |
| **Regulator** | LM317 — adjustable linear regulator |
| **Rectification** | Full-wave bridge — discrete diodes |
| **Smoothing** | 470 µF reservoir + 10 µF output |
| **Fabrication** | In-house etch + hand-populated |
| **Verification** | Multimeter-based test, load test at multiple Vout points |
| **Codes** | CSA / CEC alignment per ECP455 deliverable |

---

## What I learned

- **Linear regulators are the right tool for a learning project.** Not the most efficient, but the design space is small enough to actually understand every component. Good fundamentals before moving on to switching.
- **Layout decisions show up in test.** Trace width, ground-plane decisions, and capacitor placement all turned into measurable noise differences. Saw it on the bench.
- **Engineering codes are a feature, not a tax.** Treating the code requirements (fusing, isolation, conductor spacing) as design constraints made the design more defensible — and the documentation almost wrote itself.
- **In-house etch is humbling.** Mask transfer, etch time, drilling — every step has its own failure mode. Made me appreciate professional PCB fabs.

---

## Repo contents

```
.
├── README.md
├── schematic/            # PADS Logic schematic source + PDF export
├── layout/               # PADS Layout source + Gerber output
├── docs/
│   ├── bom.md
│   ├── codes-compliance.md
│   ├── test-record.md
│   └── safety-justification.md
└── assets/
    ├── pads-logic-schematic.png
    ├── pads-layout.png
    ├── etched-board.jpeg
    └── populated-board.jpeg
```

---

📫 **Harpreet Singh** — [harpreetsingh.cloud](https://harpreetsingh.cloud) · [GitHub](https://github.com/harpreetsingh52004)
