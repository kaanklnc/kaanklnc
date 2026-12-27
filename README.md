# Kaan Kılınç

**Computer Engineering Student · Embedded Systems & Bare-Metal Programming**

I am a Computer Engineering student with a strong interest in embedded systems, low-level C programming, and understanding how hardware works under the hood. I enjoy building bare-metal firmware on ARM Cortex-M microcontrollers—writing register-level drivers directly from reference manuals rather than relying on high-level abstractions.

---

### What I Work On

- **Bare-Metal Firmware:** Writing STM32 peripheral drivers directly from reference manuals without ST HAL or CMSIS
- **Low-Level System Setup:** Custom linker scripts (`.ld`), startup code, vector tables, and clock tree configuration
- **Modular Firmware Design:** Separating MCU drivers (`mcu/`), board support packages (`bsp/`), and application logic
- **Hardware Debugging:** Flashing and debugging on-target with OpenOCD, GDB, and ST-Link

---

### Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | C, C++, Python |
| **MCUs** | STM32F103 (ARM Cortex-M3), ESP32 |
| **Peripherals & Protocols** | RCC, GPIO, EXTI, NVIC, Timers, PWM, ADC, UART, SPI, I²C |
| **Toolchain & Debug** | `arm-none-eabi-gcc`, Make, Linker Scripts, OpenOCD, GDB, ST-Link V2, STM32CubeIDE |
| **Environment** | Linux, Git, VS Code |

---

### Projects

- **[stm32f103c8t6_bare_metal_driver](https://github.com/kaanklnc/stm32f103c8t6_bare_metal_driver)**  
  Pure bare-metal C firmware and modular driver architecture (`mcu/`, `bsp/`, `application/`) for the STM32F103C8T6 (Blue Pill) with zero HAL/CMSIS. Covers custom startup code, linker script, 72 MHz PLL clock setup, EXTI/NVIC interrupts, timers/PWM, ADC, I²C, SPI, and an interrupt-driven UART CLI.

- **[Arduino-Light-Following-Robot-Car](https://github.com/kaanklnc/Arduino-Light-Following-Robot-Car)**  
  Sensor-driven autonomous light-tracking robot platform implemented in C++ with differential motor control.

---

### Contact

- Email: [kaanklncdevelopment@gmail.com](mailto:kaanklncdevelopment@gmail.com)
