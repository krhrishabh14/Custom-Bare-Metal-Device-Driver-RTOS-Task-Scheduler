# Bare-Metal STM32 Drivers with FreeRTOS

A design for STM32F4 firmware with register-level I2C and USART drivers and FreeRTOS tasks, without the vendor HAL.

> **Status: design only.** This repository has no code yet. The sections below describe the planned design, not finished or measured work.

## Architecture

```text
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

## Planned drivers and tasks

### 1. Bare-Metal I2C Driver

* **Register Control**: Directly manipulates `I2C_CR1`, `I2C_CR2`, `I2C_OAR1`, `I2C_DR`, and status registers `I2C_SR1` / `I2C_SR2`.
* **Features**: Implements master mode read/write sequences, start/stop bit generation, ACK/NACK signaling, and bus error recovery without blocking delays.

### 2. Bare-Metal USART Driver with Circular Buffers

* **Interrupt-Driven RX/TX**: Non-blocking serial telemetry utilizing USART NVIC interrupt handlers (`USART2_IRQHandler`).
* **Lock-Free Ring Buffers**: High-efficiency thread-safe FIFO memory layout for incoming/outgoing byte streams.

### 3. FreeRTOS Real-Time Execution Engine

* **Deterministic Priority Scheduling**:
* **PID Task (Priority 4)**: Executes periodic **500 Hz** control updates driven by a FreeRTOS hardware timer tick.
* **Sensor Task (Priority 3)**: Fetches raw I2C sensor data every **10 ms** and enqueues payload packets.
* **Telemetry Task (Priority 2)**: Flushes serial queues over UART upon receiving FreeRTOS Mutex/Semaphore notifications.


* **Synchronization**: Uses counting semaphores, mutexes for shared I2C bus locking, and queues for inter-task communication.

## Next steps

- [ ] Write the GPIO and USART drivers and test them on a board
- [ ] Add the interrupt-driven I2C driver
- [ ] Add the FreeRTOS tasks, then measure timing and memory use

## Author

**Hrishabh Kumar** · [GitHub](https://github.com/krhrishabh14) · [LinkedIn](https://www.linkedin.com/in/hrishabh-kumar-01b941282)
