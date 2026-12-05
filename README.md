# TMC2209 Stepper Motor Driver Module

A compact stepper motor driver module PCB designed in KiCad around the **TMC2209** (`U1`) silent stepper driver IC with a thermal pad footprint.

## Board & Circuit Overview
- **Stepper Driver IC:** **TMC2209** (`U1`) with exposed thermal pad and via array for heat dissipation
- **Headers, Jumpers & Terminals:** Dual pin headers (`J1` and opposite header row), jumper (`JP1`), and power/motor connection (`J2`)
- **Adjustment & Passives:** Trimmer/adjustment footprint (`RV1`), capacitors (`C1`–`C9`), and resistors (`R1`–`R5`)

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files
- `TMC2209 Driver Module_2.jpg` — 3D PCB preview image

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill files generated in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
