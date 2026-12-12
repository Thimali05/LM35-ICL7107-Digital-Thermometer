# LM35–ICL7107 Digital Thermometer

A **microcontroller-free digital thermometer** designed and implemented for **IE2044 – System Modeling and Prototyping** at **Sri Lanka Institute of Information Technology (SLIIT)**.

This project measures temperature using an **LM35 temperature sensor**, converts the analog signal into a digital value using the **ICL7107**, and displays the result on **7-segment displays**. The system was developed through **simulation, breadboard verification, PCB design, and manual PCB fabrication**.

---

## Real Working Prototype

<p align="center">
  <img src="assets/media/powered-prototype.jpg" alt="Powered LM35 digital thermometer prototype" width="420"/>
</p>

The photograph above shows the **powered prototype** displaying a live temperature reading on the fabricated PCB.

---

## Demonstration Video

GitHub README files do not always provide reliable inline playback for local MP4 files, so the demonstration video is linked below:

- [▶ Watch the demonstration video](assets/media/demonstration.mp4)

You can also use the prototype image above as the preview image for the video section.

---

## System Overview

<p align="center">
  <img src="assets/system.svg" alt="System architecture diagram" width="760"/>
</p>

### Main Functional Blocks
- **LM35** – temperature sensor with an output of approximately **10 mV/°C**
- **ICL7107** – analog-to-digital converter with direct 7-segment display driving
- **7-segment displays** – temperature output display
- **Supporting analog circuitry** – reference, oscillator, filtering and power-supply network

---

## Breadboard Prototype

<p align="center">
  <img src="assets/media/breadboard.jpeg" alt="Breadboard implementation of the digital thermometer" width="420"/>
</p>

Before PCB fabrication, the circuit was tested on a breadboard to verify that the sensor, ADC, and displays worked correctly under real operating conditions.

---

## Circuit Simulation

<p align="center">
  <img src="assets/simulation/temperature-30C.png" alt="Proteus simulation output at 30 degrees Celsius" width="760"/>
</p>

The circuit was first validated in **Proteus**. The simulation verified that the system correctly converted the LM35 sensor output and displayed the corresponding temperature value. Additional simulations were tested for **20°C**, **27°C**, and **30°C**.

---

## PCB Design

<p align="center">
  <img src="assets/hardware/pcb-layout.png" alt="Single-layer PCB layout designed in EasyEDA" width="500"/>
</p>

The PCB was designed in **EasyEDA** as a **single-layer board**. Manual routing was used to keep the design suitable for local fabrication.

---

## PCB Fabrication Process

### Etched Board
<p align="center">
  <img src="assets/media/etched-board.jpeg" alt="Etched PCB board" width="360"/>
</p>

### Assembled Board Before Full Power Test
<p align="center">
  <img src="assets/media/assembled-board.jpeg" alt="Assembled PCB before full test" width="360"/>
</p>

These images show the manually fabricated PCB during the manufacturing and assembly stages.

---

## Engineering Workflow

1. **Designed and simulated** the LM35–ICL7107 thermometer circuit in **Proteus**
2. **Validated** the circuit on a **breadboard**
3. Recreated the schematic and designed a **single-layer PCB** in **EasyEDA**
4. Performed **manual PCB fabrication** using etching and drilling
5. **Assembled and tested** the final prototype

---

## Challenges Faced

- Maintaining a **single-layer PCB** without track conflicts
- Reducing **noise** during breadboard testing
- Ensuring **stable power supply conditions**
- Matching available **component footprints** with the PCB design
- Handling **manual etching, drilling, and soldering** challenges

---

## Technologies and Components

**LM35 · ICL7107 · 7-Segment Displays · Analog Electronics · Proteus · EasyEDA · PCB Design · PCB Fabrication · Hardware Testing**

---

## Contributors

- **Dulwan Dahan**
- **U. S. T. Perera**

Group 1 — IE2044 Final Assignment

---

## Notes

- This repository documents a **group academic project**.
- The original assignment report contains additional details on simulation, testing, PCB design, and fabrication.
- The full report and native project files can be added later if you decide they are appropriate for public release.
