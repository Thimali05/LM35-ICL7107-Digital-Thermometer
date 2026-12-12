# LM35–ICL7107 Digital Thermometer

**A microcontroller-free temperature measurement and digital display system** designed, simulated, prototyped, and built on a manually fabricated single-layer PCB for **IE2044 — System Modeling and Prototyping**, Sri Lanka Institute of Information Technology (SLIIT).

## System architecture

![Digital thermometer signal-flow architecture](assets/system.svg)

| Stage | Component | Function |
| --- | --- | --- |
| Temperature sensing | LM35 | Produces an analog signal at approximately 10 mV/°C |
| Analog-to-digital conversion | ICL7107 | Converts the sensor voltage and directly drives the display |
| Temperature indication | Common-anode seven-segment displays | Displays the measured temperature |
| Supporting circuitry | Reference, oscillator, filtering and ±5 V supply | Provides conversion scaling and reliable operation |

The system does **not** use a microcontroller or require embedded firmware.

## Engineering workflow

1. **Circuit simulation — Proteus:** Modelled the LM35–ICL7107 signal path and checked nominal temperature inputs of 20°C, 27°C and 30°C.
2. **Breadboard testing:** Assembled and tested the sensor, converter, supporting components and seven-segment displays.
3. **Schematic capture — EasyEDA:** Recreated the validated circuit for PCB design.
4. **Single-layer PCB layout:** Manually routed connections to support practical in-house fabrication.
5. **Physical fabrication and testing:** Transferred the PCB pattern, etched copper, drilled holes, assembled and soldered the circuit, and addressed connectivity issues.

## Hardware and practical engineering

The PCB was designed for single-layer fabrication, with jumper connections used where routing constraints made them necessary. Practical issues included wiring-induced noise, power-supply stability, seven-segment display brightness, incorrect component footprints, etching irregularities and repaired copper tracks. The layout includes positions for optional filtering components that were not all populated in the final prototype.

## Validation

The original assignment report documents:
- Proteus simulation examples at nominal **20°C, 27°C and 30°C**;
- Breadboard tests showing the temperature reading responding to ambient changes and hand warming;
- EasyEDA schematic and single-layer board layout;
- Photographs of the etched board, assembled PCB and working prototype.

**Scope:** These are project-reported simulation and qualitative hardware results, not independently calibrated accuracy measurements. The physical prototype uses two display digits, while simulation illustrations show three display positions.

## Project files

- `assets/system.svg` — engineering signal-flow diagram.
- `hardware/` — circuit schematic and PCB layout screenshots (in the companion media package).
- `simulation/` — Proteus simulation screenshots (in the companion media package).
- `media/` — breadboard, fabrication and powered-prototype photographs plus demonstration video (in the companion media package).
- `docs/notes.md` — source material and document-sharing notes.

*Original media files are being added separately. The full student assignment report and native EasyEDA project are not published here until personal metadata and group-project sharing rights have been reviewed.*

## Contributors

**Dulwan Dahan** and **U. S. T. Perera** — IE2044 Group 1 academic project, SLIIT.

Documentation is based on the group's final assignment report. This repository describes the completed project and its engineering process, without claiming independently verified performance figures.

## Tools and technologies

**LM35 · ICL7107 · Analog Electronics · Seven-Segment Displays · Proteus · EasyEDA · PCB Design · PCB Fabrication · Hardware Testing**
