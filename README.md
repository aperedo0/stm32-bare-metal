# STM32 Bare Metal Firmware

A register level firmware project written in C for the STM32 NUCLEO-F446RE without using STM32 HAL or an RTOS.

## Features

* Direct access to memory mapped peripheral registers
* Peripheral clock configuration through RCC
* GPIO input and output configuration
* Bit manipulation using masks and shifts
* User button polling
* LED control through the BSRR register
* USART2 serial transmission at 115200 baud
* Baud rate calculation using the peripheral clock frequency

## Hardware

| Pin | Function |
|---|---|
| PA5 | Green LED |
| PC13 | User button |
| PA2 | USART2 transmit |

## Build and Run

1. Clone the repository.
2. Import the project into STM32CubeIDE.
3. Build and flash the firmware.
4. Open a serial terminal at 115200 baud.
5. Press the reset button to receive the startup message.
6. Press and release the user button to control the LED.

## Hardware Verification

The firmware was tested on the physical Nucleo board to verify GPIO operation, button polling, LED control, and UART transmission.

## Purpose

This project demonstrates the underlying microcontroller fundamentals that hardware abstraction libraries normally handle.

## Companion Project

[STM32 Sensor Node](https://github.com/aperedo0/stm32-sensor-node)

The companion project builds upon these fundamentals using STM32 HAL, FreeRTOS, sensor communication, and automated firmware testing.
