# STM32F103C8T6 Breakout Board (KiCad)

Breakout board design targeting **55 mm x 35 mm** for the Gahan AI assignment.

## Repository Structure
- `/kicad` — KiCad project, schematic, and PCB source files (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`)
- `/fabrication` — Gerber ZIP, BOM CSV, and CPL/CPS placement CSV
- `/docs` — Schematic PDF and PCB layout PDF

## Fabrication & DRC Notes
- DRC verified in KiCad.
- JLCDFM reported **4 non-blocking `F.Cu` sharp-corner warnings** (no blocking errors).