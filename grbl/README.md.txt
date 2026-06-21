# Custom GRBL Firmware for 2D CNC Laser Cutter

**Developed & Customized by:** Omar Jamal Shqair  
**Target Project:** Local Low-Cost Two-Dimensional (2D) Computer Numerical Control (CNC) Machine

---

This repository contains a modified version of the **GRBL firmware**, specifically optimized and configured by Omar Shqair for a local, low-cost two-dimensional (2D) CNC laser cutting machine.

## ??? Hardware Specifications
- **Microcontroller:** Arduino Uno
- **Drivers:** TB6600 Stepper Motor Drivers
- **Motors:** NEMA 23 Stepper Motors
- **Actuator:** 2D Laser Head

## ?? Key Modifications & 2D Optimization
To ensure precise wood engraving and smooth motion control, the following configurations were customized in `config.h`:

1. **2D Optimization (Z-Axis Disabled):** Completely disabled the Z-axis control and omitted its corresponding limit switch configuration to optimize the firmware specifically for 2D laser cutting operations (X and Y axes only).
2. **Homing Routine Modification:** Adjusted the homing cycle to bypass the Z-axis homing sequence and ignore the Z-limit switch input, preventing false alarms and ensuring proper 2D machine calibration.
3. **Steps per mm (`$100`, `$101`):** Calibrated to match the NEMA 23 microstepping and pulley ratio for maximum precision.
4. **Laser Mode Enabled (`$32=1`):** Configured to dynamically control laser power during acceleration and deceleration to prevent burning at the corners.
5. **Hard Limits Adjustment:** Enabled for machine safety and precise positioning on X and Y axes.

## ?? How to Use
1. Download or clone this repository.
2. Add the folder as a library into your Arduino IDE.
3. Open the `grblUpload` example and flash it to your Arduino Uno.