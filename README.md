# Ball Balancing Robot — STM32 Control Firmware

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-blue)
![Language](https://img.shields.io/badge/Language-C%20%28STM32%20HAL%29-informational)
![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE-orange)

Real-time **STM32F103 (Blue Pill)** control firmware written in **C (STM32 HAL)** for a three-servo ball-balancing platform. The microcontroller receives live `(X, Y)` ball coordinates over **USB CDC**, computes platform tilt via a **2-axis PID controller** and **inverse kinematics**, and drives three servo motors using **50 Hz hardware PWM (`TIM2`)**.

![Hardware Setup](Image/Hardware_Setup.jpg)

> **Demo Video:** [`Image/demo.mp4`](Image/demo.mp4)

---

## Team & Role Breakdown

This robot was built as a **5-member team project**:
* **STM32 Control Firmware (this repository) — Abdelaziz Hassan:** USB CDC coordinate reception and parsing, 2-axis PID stabilization, 3-servo inverse kinematics, `TIM2` hardware PWM actuation, and ball-loss neutral failsafe timeout.
* **Computer Vision & Mechanical Assembly — Teammates:** External camera tracking script (streaming `X,Y` coordinates over USB) and physical 3-RPS platform fabrication *(not included in this firmware-only repository)*.

---

## System Overview

1. **Coordinate Reception (`USB CDC`):** An external vision script sends `"X,Y"` pixel coordinates over USB virtual COM port, received asynchronously by the STM32 USB middleware callback (`usbd_cdc_if.c`).
2. **2-Axis PID Control:** Computes corrective platform tilt outputs from the ball's `(X, Y)` offset relative to the platform center.
3. **Inverse Kinematics:** Converts desired platform tilt into individual target angles for the three servo actuators (`A`, `B`, `C`) arranged around the base.
4. **Hardware PWM Actuation (`TIM2`):** Generates `50 Hz` (`20 ms` period, `1 µs` timer resolution at `72 MHz` system clock) PWM signals on `TIM2` Channels 1, 2, and 4.
5. **Ball-Loss Failsafe (`500 ms` timeout):** If no valid ball coordinates arrive within `500 ms`, the firmware automatically returns all three servos to their calibrated neutral angles.

![Control Logic](Image/Code_logic.jpg)

---

## Hardware Used (Firmware Subsystem)

| Component | Description |
| :--- | :--- |
| **STM32 Blue Pill (`STM32F103C8T6`)** | `72 MHz` ARM Cortex-M3 microcontroller |
| **3× Hobby Servo Motors** | Platform tilt actuators driven via `TIM2` PWM (`CH1`, `CH2`, `CH4`) |
| **USB Cable (Micro-USB)** | USB CDC virtual serial link receiving `"X,Y"` ball coordinates |
| **ST-LINK V2** | SWD programmer and debugger |

---

## Firmware Architecture

| File | Description |
| :--- | :--- |
| `Core/Src/main.c` | Clock (`72 MHz`), `TIM2` PWM, and USB init; event-driven control loop & `500 ms` neutral timeout |
| `Core/Src/Control_Functions.c` | 2-axis PID controller, 3-servo inverse kinematics, and PWM pulse mapping |
| `Core/Inc/Control_Functions.h` | Control & kinematics function prototypes |
| `Core/Src/shared_variables.c` | Shared state, mechanical geometry constants, PID gains, and neutral angles |
| `Core/Inc/shared_variables.h` | Extern declarations for shared control state |
| `Core/Src/usbd_cdc_if.c` | USB CDC receive callback setting `datareceived` buffer on incoming packets |

---

## Building & Flashing

* Core source files are organized under `Core/Inc` and `Core/Src` for direct code review.
* A complete, ready-to-import **STM32CubeIDE** project archive is available in [`Resources/Full_project_ready_to_run.zip`](Resources/Full_project_ready_to_run.zip): extract the archive, open it in **STM32CubeIDE**, build, and flash via **ST-LINK V2**.
