# stm32-dht11-uart-monitor-with-custom-NEEVEE-shield-board
Bare-metal/HAL embedded C firmware for reading DHT11 temperature and humidity sensors via custom microsecond bit-banging, featuring real-time UART telemetry and button-controlled LED bar output on a custom Neevee STM32F030R8 board.

A bare-metal/HAL embedded C firmware project developed for a custom **Neevee STM32 board** (`STM32F030R8`). This application implements a microsecond-precision bit-banging driver to capture 40-bit data frames from a **DHT11 sensor**, validates checksums, streams live telemetry over **USART2** to a PC serial terminal, and dynamically drives an LED bar based on physical onboard switch inputs.

---

## Key Features
* **Custom Single-Wire Bit-Banging Driver:** Utilizes a hardware timer (`TIM14` configured at a 1 MHz tick rate / $1\,\mu\text{s}$ resolution) to precisely manage the DHT11 start signal, sensor response handshake, and 40-bit pulse-width decoding.
* **Data Integrity Verification:** Performs 8-bit checksum validation (`Byte 0 + Byte 1 + Byte 2 + Byte 3 == Byte 4`) to prevent corrupted sensor frames from being processed or transmitted.
* **Real-Time UART Telemetry:** Automatically formats and streams live temperature (°C) and humidity (%) readings over USART2 at **115200 baud** to Tera Term or PuTTY.
* **Interactive Onboard Controls:** Multiplexes push-button inputs (`GPIOC`) to toggle local LED bar indicators (`GPIOB`) displaying discrete temperature and humidity condition levels.

---

## Hardware & Software Stack
* **Microcontroller:** Neevee custom board featuring an **STM32F030R8** (ARM Cortex-M0, running at 48 MHz via HSI PLL)
* **Sensor:** DHT11 Digital Temperature & Humidity Sensor
* **Peripherals Used:** GPIO (Input/Output with Pull-Up), TIM14 (Microsecond Delay Counter), USART2 (Serial Telemetry)
* **IDE & Toolchain:** STM32CubeIDE, STM32CubeMX, Embedded C (STM32F0 HAL)
* **Serial Terminal:** Tera Term / PuTTY (115200 baud, 8-N-1)

---

## Pinout & Hardware Connections

| Component / Interface | Neevee Board Pin | Function / Description |
| :--- | :--- | :--- |
| **DHT11 Data** | `PA8` | Bidirectional single-wire data line (with external pull-up) |
| **USART2 TX** | `PA2` | Serial transmit to USB-to-TTL RX |
| **USART2 RX** | `PA3` | Serial receive from USB-to-TTL TX |
| **LED Bar Level 1–4** | `PB10`, `PB4`, `PB5`, `PB3` | Active-low/high status display outputs |
| **Mode Switches (SW1/SW2)** | `PC0`, `PC1` | Pull-up input buttons for telemetry display toggling |

---

## Firmware Architecture & Logic
1. **System Initialization:** Configures the 48 MHz system clock, enables GPIO ports A, B, and C, initializes USART2 at 115200 baud, and starts TIM14 as a free-running microsecond counter.
2. **Sensor Polling Loop:** Every 2 seconds (`HAL_GetTick()`), the microcontroller pulls `PA8` LOW for 20 ms to initiate the DHT11 measurement cycle, listens for the sensor response pulse, and reads 5 consecutive bytes.
3. **Data Processing & Transmission:** Upon successful checksum verification, temperature and humidity values are updated globally and transmitted via `HAL_UART_Transmit`. If communication fails, an error message is sent to the serial monitor.

---

## Serial Output Preview
```text
--- DHT11 Sensor Started ---
Temperature: 29 C | Humidity: 64 %
Temperature: 29 C | Humidity: 64 %
Temperature: 30 C | Humidity: 65 %
