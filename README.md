# Christopher Fonseca — Embedded Systems & Firmware Portfolio

M.S. Computer Engineering student at NYU Tandon focused on **bare-metal firmware**, **embedded hardware integration**, and **wireless/RF systems**. I design hardware–software systems from register-level MCU configuration and sensor characterization through mechanical prototyping.

---

## Featured Projects

### **Accordion MIDI Controller — 120-Key Hall-Effect Matrix on STM32G4** *(In Progress)*
*Velocity-sensitive Stradella bass MIDI controller using an analog multiplexer tree and custom FDM housings.*

- **Bare-Metal STM32G4 Firmware:** Configured 170 MHz SYSCLK and 42.5 MHz ADC clock (verified via MCO on oscilloscope) with atomic `BSRR` register writes to scan 128 Hall-effect channels in ~350 µs (~1.4 µs/channel).
- **Sensor & Magnet Characterization:** Built custom 3D-printed screw/shim jigs to evaluate linear Hall sensors against neodymium disk magnets, achieving ~0.05 mm position resolution (~100 counts/mm sensitivity, 5.1-count noise floor) without adjacent-key crosstalk.
- **Multiplexer & Mechanical Design:** Architected an 8-mux parallel ADC input topology accounting for `CD7064BMS` settling times and designed modular press-fit key housings in Fusion 360.

**[View Build Log & Data →](projects/Accordion/accordion.md)**

---

### **UrbanNAV — Offline Indoor Navigation via BLE Fingerprinting**
*On-device indoor positioning using Zephyr RTOS beacons and Kalman-filtered RSSI fingerprinting.*

- **Embedded & Mobile Stack:** nRF52840 beacons running Zephyr RTOS (Embedded C) with custom BLE GATT configuration paired with an offline Android/Kotlin positioning client.
- **Signal Processing & Localization:** Replaced unstable trilateration/centroid estimates with weighted k-NN fingerprinting stabilized by 1D RSSI and 2D position Kalman filters.

**[View Full Project →](projects/UrbanNAV/urbannav.md)**

---

## Additional Projects

### **Smart Basketball Return Turret**
`STM32F103` • `Stepper Control` • `Modulated IR` • `GT2 Belt Drive` • `Fusion 360`  
Automated directional ball-return turret using EXTI-driven TSOP IR zone detection and a turntable-bearing GT2 drivetrain refined across three mechanical revisions.  
**[View Project →](projects/turret/turret.md)**

### **TouchLock — Biometric Smart Lock**
`Raspberry Pi` • `Python` • `UART` • `PWM Servo` • `SMTP Alerts`  
Modular access-control prototype integrating optical fingerprint authentication, servo actuation, TTS feedback, and automated intruder photo alerts.  
**[View Project →](projects/TouchLock/TouchLock.md)**

### **Thermal Object Detection & Logging System**
`Raspberry Pi` • `MLX90640 IR Array` • `I²C` • `Google Sheets API`  
Real-time thermal imaging pipeline that segments warm objects by contiguous pixel size and temperature and streams telemetry to Google Sheets.  
**[View Project →](projects/IR/IR_detection.md)**

---

## Skills

- **Embedded & Firmware:** STM32 (G4/F1, CMSIS/register-level & HAL), nRF52840 (Zephyr RTOS), Embedded C/C++, ARM Cortex-M, ADC/DMA, Timers, EXTI, UART/I²C/SPI, USB-MIDI, BLE GATT
- **RF & Test Equipment:** Oscilloscopes, spectrum analyzers, superheterodyne receivers, spread spectrum, TDMA, ZigBee, BER testing
- **Software & CAD:** Python, Kotlin (Android), Git, Linux/Bash, Fusion 360, FDM 3D Printing

---

## Resume & Contact
- **[Download Resume (PDF)](Christopher_Fonseca_Resume.pdf)**
- **Email:** cjf8329@nyu.edu | **GitHub:** [github.com/cjf8329](https://github.com/cjf8329) | **LinkedIn:** [linkedin.com/in/christopherfonseca](https://www.linkedin.com/in/christopherfonseca/)
