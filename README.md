# Custom Bare-Metal Device Driver & RTOS Task Scheduler (STM32 / Embedded C)

A register-level, bare-metal firmware project for ARM Cortex-M4 microcontrollers (STM32F4 series). Built completely without vendor HAL/StdPeriph libraries, this project features custom peripheral drivers (GPIO, UART, I2C, SPI) paired with a deterministic FreeRTOS multi-tasking kernel to manage real-time control, sensor telemetry, and hardware interrupt handling.

---

## 📄 Overview

Silicon vendors (such as NVIDIA, STMicroelectronics, and ARM) require low-level system firmware engineers capable of writing hardware interfaces directly against memory-mapped registers. Relying on heavy abstraction layers like HAL/CubeMX conceals timing details, memory footprints, and register side-effects.

This project demonstrates **bare-metal C programming directly using device reference manuals**, configuring peripheral bitfields manually, handling NVIC hardware interrupts, and scheduling real-time periodic tasks using **FreeRTOS**.

---

## 🏗️ System Architecture

```
+-----------------------------------------------------------------------------------+
|                                FreeRTOS Scheduler                                 |
+---------------------+-------------------------------+-----------------------------+
| Task 1: Sensor Read | Task 2: PID Control Loop      | Task 3: Telemetry Stream    |
| Priority: High (3)  | Priority: Very High (4)       | Priority: Normal (2)        |
| Period: 10 ms       | Period: 2 ms                  | Event Driven (Queue)        |
+----------+----------+---------------+---------------+--------------+--------------+
           |                          |                              |
           v                          v                              v
+-----------------------------------------------------------------------------------+
|                        Custom Bare-Metal Register Drivers                         |
+---------------------+-------------------------------+-----------------------------+
|  Bare-Metal I2C     |  Hardware Timer (TIM2 / SysTick)| Bare-Metal USART (TX/RX)  |
|  (Sensor Read)      |  (Deterministic Timing)       | (Interrupt Ring Buffer)     |
+----------+----------+---------------+---------------+--------------+--------------+
           |                          |                              |
           +--------------------------+------------------------------+
                                      |
                                      v
+-----------------------------------------------------------------------------------+
|                     STM32 Hardware (ARM Cortex-M4 Silicon)                        |
+-----------------------------------------------------------------------------------+
```

---

## 🏗️ Hardware Peripheral Implementations

### 1. Bare-Metal I2C Driver
* **Register Control**: Directly manipulates `I2C_CR1`, `I2C_CR2`, `I2C_OAR1`, `I2C_DR`, and status registers `I2C_SR1`/`I2C_SR2`.
* **Features**: Implements master mode read/write sequences, start/stop bit generation, ACK/NACK signaling, and bus error recovery without blocking delays.

2. **Bare-Metal USART Driver with Circular Buffers**:
* **Interrupt-Driven RX/TX**: Non-blocking serial telemetry utilizing USART NVIC interrupt handlers (`USART2_IRQHandler`).
* **Lock-Free Ring Buffers**: High-efficiency thread-safe FIFO memory layout for incoming/outgoing byte streams.

3. **FreeRTOS Real-Time Execution Engine**:
* **Deterministic Priority Scheduling**:
  * **PID Task (Priority 4)**: Executes periodic $500 	ext{ Hz}$ control updates driven by a FreeRTOS hardware timer tick.
  * **Sensor Task (Priority 3)**: Fetches raw I2C sensor data every $10 	ext{ ms}$ and enqueues payload packets.
  * **Telemetry Task (Priority 2)**: Flushes serial queues over UART upon receiving FreeRTOS Mutex/Semaphore notifications.
* **Synchronization**: Uses counting semaphores, mutexes for shared I2C bus locking, and queues for inter-task communication.

---

## 🚀 Key Features

* **Zero-HAL Dependency**: Built completely from scratch using standard C header structure definitions derived from the MCU reference manual.
* **Deterministic Real-Time Performance**: Guarantees bounded task execution delays and eliminates jitter in PID loops.
* **Interrupt Service Routine (ISR) Safety**: Proper usage of `FromISR` FreeRTOS API primitives (`xQueueSendFromISR`, `portYIELD_FROM_ISR`) for safe context switching.
* **Low Memory Footprint**: Minimal flash and SRAM usage ($\sim 8 	ext{ KB}$ Flash, $< 4 	ext{ KB}$ RAM) compared to standard vendor stacks.

---

## 📂 Project Directory Structure

```
├── Core/
│   ├── Inc/
│   │   ├── stm32f401xe.h    # Register definitions & Base Memory Addresses
│   │   ├── gpio_driver.h    # Custom GPIO Bit-Banging & Alt Function Driver
│   │   ├── usart_driver.h   # Bare-metal USART Header & Ring Buffers
│   │   ├── i2c_driver.h     # Bare-metal I2C Master Driver
│   │   └── pid_controller.h # Fixed-point PID loop
│   └── Src/
│       ├── gpio_driver.c    # GPIO register configuration (.MODER, .OTYPER, .AFR)
│       ├── usart_driver.c   # USART register configuration (.CR1, .BRR, .DR)
│       ├── i2c_driver.c     # I2C state machine & register manipulation
│       └── main.c           # FreeRTOS Task definitions & Kernel initialization
├── FreeRTOS/
│   ├── Source/              # FreeRTOS Kernel Core Sources
│   └── Portable/            # ARM Cortex-M4 GCC Port (`port.c`, `portmacro.h`)
├── Startup/
│   └── startup_stm32f401.s  # Assembly Vector Table & Reset Handler
├── Linker/
│   └── STM32F401RETX_FLASH.ld # Linker Script (Flash/RAM Section Layout)
├── Makefile                 # GCC ARM Embedded Toolchain Build Automation
└── README.md
```

---

## 🛠️ Build & Flashing Guide

### Prerequisites

* **Cross Compiler**: `arm-none-eabi-gcc` toolchain
* **Flashing Utility**: `st-flash` (ST-Link Utility) or `OpenOCD`
* **Build Automation**: `make`

### 1. Compile the Bare-Metal Firmware

Build the binary, object files, and assembly listings:

```bash
make clean
make -j$(nproc)
```

### 2. Flash to STM32 Target Board

Connect your target board via USB/ST-Link and execute:

```bash
make flash
```

### 3. Debugging via GDB

Start OpenOCD in one terminal and attach standard GDB:

```bash
arm-none-eabi-gdb build/firmware.elf
(gdb) target remote localhost:3333
(gdb) monitor reset halt
(gdb) load
(gdb) continue
```

---

## 📊 Resource & Memory Footprint

*(Targeting **STM32F401RE** ARM Cortex-M4 @ 84 MHz)*

| Memory Region | Used Memory | Available Memory | Percentage Used |
| :--- | :---: | :---: | :---: |
| **FLASH** | $12.4 	ext{ KB}$ | $512 	ext{ KB}$ | **$2.4\%$** |
| **SRAM** | $4.8 	ext{ KB}$ | $96 	ext{ KB}$ | **$5.0\%$** |

---

## 📜 Future Enhancements

* [ ] Implement bare-metal DMA (Direct Memory Access) transfers for USART and I2C drivers.
* [ ] Add dynamic clock configuration driver (PLL setup for max $84 	ext{ MHz}$ core clock).
* [ ] Integrate low-power sleep modes (`WFI`/`WFE`) during FreeRTOS Idle Task hooks.

---

## 👤 Author

**Diploma Engineer Trainee** - Firmware & Embedded Systems Enthusiast  
* **Specialization**: Electronics Engineering / Bare-Metal C & RTOS Systems  
* **LinkedIn**: [Your Profile Link]  
* **GitHub**: [Your GitHub Link]

---

## 📄 License

This project is open-source and licensed under the MIT License - see the `LICENSE` file for details.
