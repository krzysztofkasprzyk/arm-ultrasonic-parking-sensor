# Ultrasonic Parking Sensor · ARM Firmware

Firmware for an MKL05Z4-based parking aid. The controller measures the ultrasonic echo interval, displays distance on a 16×2 LCD and uses PWM for proximity feedback.

**Technology stack** · Embedded C, NXP KL05, TPM, PIT, PWM, I²C, LCD1602

## How it works

The sensor sends an ultrasonic pulse and measures the time until its echo returns. The firmware converts that delay into distance. A driver can read the LCD or listen to the speaker as the obstacle gets closer.

## Follow the measurement

- [main.c](main.c) coordinates the measurement and display logic.
- [TPM.c](TPM.c) and [pit.c](pit.c) handle timer functions.
- [lcd1602.c](lcd1602.c) and [i2c.c](i2c.c) provide the display interface.

Import the source files into an MKL05Z4 project with the matching device headers, startup code and linker script. Review [board definitions](frdm_bsp.h) against the wiring before flashing.

**Authors** · Krzysztof Kasprzyk and Rafał Piwowarczyk

![Project illustration](image.png)

## Project photos and diagrams

![image](https://github.com/kkkasprzyk/ARM-Parking-Sensor/assets/56090710/00e85fa2-e35e-456a-b936-1a49c1190f1b)

![image](https://github.com/kkkasprzyk/ARM-Parking-Sensor/assets/56090710/0fa7678c-fdcf-4bfa-a5e3-e9552e91e2b6)
