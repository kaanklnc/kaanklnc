# Kaan Kılınç

**Embedded Systems & Bare-Metal Firmware Developer**

Focused on low-level C programming, ARM Cortex-M microcontrollers, and register-level peripheral driver development without vendor abstraction layers. I enjoy working close to the hardware—from custom startup code and linker scripts to interrupt-driven firmware architecture and hardware bring-up.

---

### Core Focus

- **Bare-Metal Firmware:** Register-level driver design directly from reference manuals (zero HAL / CMSIS dependencies)
- **System Bring-Up:** Custom linker scripts (`.ld`), vector tables, startup routines, and clock tree configuration
- **Firmware Architecture:** Layered separation between MCU drivers (`mcu/`), board support packages (`bsp/`), and application logic
- **Debugging & Verification:** On-chip debugging with OpenOCD, GDB, and ST-Link

---

### Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | C, C++, Python |
| **MCUs & Architectures** | ARM Cortex-M3 (STM32F103), ESP32, AVR |
| **Peripherals & Buses** | RCC, GPIO, EXTI, NVIC, Timers, PWM, ADC, UART, SPI, I²C |
| **Toolchain & Debug** | `arm-none-eabi-gcc`, Make, Linker Scripts, OpenOCD, GDB, ST-Link V2, STM32CubeIDE |
| **Environment** | Linux, Git, VS Code |

---

### Featured Projects

- **[stm32f103c8t6_bare_metal_driver](https://github.com/kaanklnc/stm32f103c8t6_bare_metal_driver)**  
  Pure bare-metal C firmware and modular peripheral driver suite for the STM32F103C8T6 (Blue Pill). Implements custom startup code, linker script, 72 MHz PLL clock configuration, hardware interrupts (EXTI/NVIC), timers/PWM, ADC, I²C, SPI, and an interrupt-driven UART CLI—organized into `mcu/`, `bsp/`, and `application/` layers with zero HAL/CMSIS.

- **[Arduino-Light-Following-Robot-Car](https://github.com/kaanklnc/Arduino-Light-Following-Robot-Car)**  
  Sensor-driven autonomous light-tracking robot platform implemented in C++ with differential motor control.

---

### Contact

- Email: [kaanklncdevelopment@gmail.com](mailto:kaanklncdevelopment@gmail.com)
