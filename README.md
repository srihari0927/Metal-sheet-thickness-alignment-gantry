# Metal Sheet Thickness & Alignment Gantry

Built for **Hardware Hackathon 4.0** at KCG College of Technology (hosted by PCB Cupid). This repository holds the mechanical, PCB, firmware, and media files for a prototype X-Y gantry that inspects and aligns metal sheets against thickness and dimension tolerances[cite: 5, 6, 10, 12, 13].

- **Live Dashboard:** https://plateform-dashboard.onrender.com (hosted separately from this repository)[cite: 4, 5, 6]

## Prototype vs. Concept Video

| Part | Hackathon Prototype | Concept Animation |
| :--- | :--- | :--- |
| Laser-cut acrylic frame & 3D-printed rack-and-pinion X-Y drive | Built | Included |
| Custom PCB(s), ESP32 controller, motor drivers & sensor wiring | Built | Included |
| Live web dashboard (`QC-01`, ±1 mm tolerance check) | Built | Included |
| Conveyor & auto-eject mechanism | Not built (time constraint) | Shown in animation |

## Repository Layout

- `hardware/` — Custom PCB archive (`.zip`), 3D-printable `.stl` files, and laser-cut `.dxf` files
- `firmware/esp32_gantry/` — Final ESP32 motor-control sketch (`.ino`)[cite: 13]
- `media/` — Prototype photos, dashboard screenshots, and concept video[cite: 13]
- `.gitignore` — Excludes build artifacts, local editor files, and secrets

## Notes

- Keep real Wi-Fi passwords, API keys, and `.env` files out of commits.
- Bill of materials (`BOM.md`) and pinout notes were not included at submission time and can be added in a later commit.
