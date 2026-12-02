# Accordion MIDI Controller — 120-Key Hall-Effect Matrix on STM32G4
*A velocity-sensitive Stradella-layout bass MIDI controller using a 128-channel analog Hall-effect multiplexer matrix, bare-metal STM32G4 firmware, and custom FDM housings.*

---

## Overview

Traditional accordion bass machines rely on mechanical linkages and binary switches, which lack MIDI velocity sensitivity and are mechanically complex to replicate from scratch. This project replaces the mechanical linkage matrix with **120 contactless linear Hall-effect sensors** paired with spring-loaded neodymium magnets, scanned by an **STM32G4** microcontroller and transmitted over **USB-MIDI**.

**Current Status:** Sensor characterization, clock/ADC architecture, and single-key mechanical prototyping are complete; scaling to a multi-key row and full 120-button panel.

---

## System Architecture

```text
[120x Spring-Loaded Keys + 1/8" Neodymium Magnets]
                         │
                         ▼ (Magnetic Flux vs. Travel)
[120x Linear Hall-Effect Sensors (Sensor A1)]
                         │
                         ▼
[8x 16-Channel Analog Multiplexers (Shared 4-Bit Select Bus)]
                         │
                         ▼ (8 Parallel Analog Inputs)
[STM32G4 ADC1 @ 42.5 MHz | SYSCLK @ 170 MHz]
                         │
                         ▼ (Velocity & Key-State Processing)
[USB-MIDI Device Output]
```

---

## Sensor & Magnet Characterization

Because 120 buttons are packed tightly on a Stradella bass grid, the magnetic assembly must deliver high position resolution over a short keystroke without saturating early or coupling into adjacent sensors.

### **Test Jig & Methodology**
- Built a custom 3D-printed characterization jig with interchangeable magnet holders and precision shims to eliminate leadscrew backlash and travel seams across the 3 mm–10 mm sweep range.
- Averaged 100–500 ADC samples per step across both North and South magnetic polarities to measure offset, sensitivity slope, and noise floor.

<p align="center">
  <img alt="Custom 3D-Printed Characterization Rig" src="media/characterization_rig.png" width="600" /><br>
  <em>Custom 3D-printed test jig and shim fixture used to sweep magnet-to-sensor separation on the STM32G4 Nucleo board.</em>
</p>

### **Sensor Comparison (1/8" Disk Magnet)**

| Candidate Sensor | Baseline Offset (counts) | Swing at 3 mm (N / S) | Slope @ 6–9 mm (counts/mm) | Noise Floor $\sigma$ (counts) | Est. Position Resolution |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Sensor A1 (Selected)** | ~1990 | -1265 / +1796 | **87 / 134** | ~5.1 | **~0.05 mm** |
| **Sensor A2** | ~2036 | -679 / +593 | 39 / 36 | ~4.6 | ~0.14 mm |
| **Sensor A3** | ~2030 | -534 / +404 | 30 / 29 | ~4.4 | ~0.27 mm |

<p align="center">
  <img alt="Characterization Results" src="media/sensor_characterization.png" width="900" /><br>
  <em>ADC output curves and local sensitivity slopes comparing Sensor A1 and A2 across 1/8" × 1/10" and 1/8" × 1/16" neodymium disk magnets.</em>
</p>

### **Key Hardware Decisions**
- **Sensor Selection:** Chose **Sensor A1**; despite a slightly higher raw count standard deviation, its ~3x steeper sensitivity slope (~100 counts/mm) yielded the lowest noise-equivalent position error (~0.05 mm).
- **Magnet Sizing:** Tested larger disk magnets and found they saturated the sensor up to ~5 mm and risked magnetic binding between neighboring keys. Selected a **1/8" diameter, 1/10" thick** disk magnet to maximize counts/mm while maintaining safe inter-key spacing.

---

## Hardware & Multiplexer Architecture

To read 128 channels (120 active keys + 8 spare) with minimal latency and pin overhead:
- **8x16 Parallel Mux Topology:** Wired 8 sixteen-channel analog multiplexers into 8 dedicated `ADC1` inputs on the STM32G4, sharing a common 4-bit address bus (`S0`–`S3`) across all multiplexers.
- **Settling Time & Impedance Budgeting:** Accounted for higher on-resistance and 10x longer settling times on `CD7064BMS` multiplexer breakouts compared to standard `CD74HC4067` switches during channel-switching delays.

<p align="center">
  <img alt="Multi-Multiplexer Breadboard Test Setup" src="media/mux_test.png" width="650" /><br>
  <em>Multi-multiplexer breadboard bench setup testing parallel ADC scanning and shared address lines.</em>
</p>

---

## Bare-Metal STM32G4 Firmware

Written directly against CMSIS device headers without heavy HAL overhead to maintain deterministic scan timing:
- **Clock Tree & Verification:** Configured `SYSCLK` to **170 MHz** and `ADC1` clock to **42.5 MHz** (staying under the 52 MHz multi-ADC limit per RM0440), verifying clock stability externally on an oscilloscope via the `MCO` pin.
- **FPU & Peripherals:** Enabled single-precision hardware floating-point support (`SCB->CPACR` CP10/CP11 full access) and configured `SysTick` and `LPUART` for telemetry and live debugging.
- **Fast Matrix Scanning:** Used atomic GPIO `BSRR` register writes to switch all 8 multiplexers simultaneously, achieving a scan budget of **~1.4 µs per channel (~350 µs total for all 128 sensors)**—well within real-time MIDI velocity-tracking requirements.

<p align="center">
  <img alt="Oscilloscope MCO Clock Verification" src="media/clock_speed_check.png" width="48%" />
  <img alt="Oscilloscope Full Matrix Scan Rate Measurement" src="media/full_scan_rate.png" width="48%" /><br>
  <em>Oscilloscope verification of STM32G4 clock tree via MCO (left) and full multiplexer matrix scan cycle timing (right).</em>
</p>

---

## Mechanical Prototyping

- Iterated press-fit magnet pockets and spring-return key plungers in **Fusion 360** and printed test fixtures in PLA/PETG.
- Validated single-key travel and live ADC readout via Cortex live watch before scaling to a 3-button row test assembly.

<p align="center">
  <img alt="Single Button Prototype Testing" src="media/single_button.png" width="650" /><br>
  <em>Single-button spring-loaded housing wired through the analog multiplexer for live travel and ADC readout testing.</em>
</p>

---

## Next Steps
- Complete 3-button row assembly and verify adjacent-channel magnetic isolation under dynamic keystrokes.
- Implement keystroke velocity calculation (first-order derivative across upper/lower travel thresholds) and USB-MIDI note-on/off packet transmission.
- Design custom PCB to replace protoboard multiplexer wiring and scale to the full 120-key panel.
