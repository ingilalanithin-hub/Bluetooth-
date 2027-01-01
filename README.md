Home Automation System Using LPC2129

Project Description

This project is a Home Automation System developed using the LPC2129 microcontroller and Embedded C programming. It allows users to control electrical appliances such as a bulb and a fan through two modes: Manual Mode and Bluetooth Mode.

Features

- Manual Mode: Controls the bulb and fan using physical switches.
- Bluetooth Mode: Controls appliances using Bluetooth commands through UART communication.
- UART Communication: Handles serial data transmission and reception.
- Timer: Generates delays using Timer 0.

Technologies Used

- LPC2129 Microcontroller
- Embedded C
- UART Communication
- GPIO Interfacing
- Bluetooth Communication

Bluetooth Commands

Command| Function
a| Bulb ON
b| Bulb OFF
c| Fan ON
d| Fan OFF
O| Exit Bluetooth Mode

Project Files

- "header.h" – Header files, pin definitions and function declarations.
- "uart0_driver.c" – UART initialization and communication.
- "delay.c" – Timer-based delay functions.
- "main.c" – Main program for appliance control.

Objective

To demonstrate home appliance automation using a microcontroller, Embedded C programming and UART-based Bluetooth communication.
