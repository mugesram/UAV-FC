# UAV-FC

Custom flight controller for research drones, designed in Altium Designer.

| 3D view | PCB layout |
|:---:|:---:|
| <img src="images/xfly-pro.png" alt="XFly Pro flight controller, 3D view" width="380"> | <img src="images/pcb-layout.png" alt="PCB layout in Altium Designer" width="380"> |

## Hardware

| Part | Component |
|---|---|
| MCU | STM32F745VIT6 |
| IMU | ICM-42688-P and ICM-45686 |
| Barometer | DPS310 and BMP388 |
| Flash | W25Q128 (16 MB) |
| Power | AP63205 5 V buck, two 3.3 V LDOs |
| Connections | 6 motor outputs, GPS, receiver, UART, I2C, SPI, USB, SWD, LED strip, buzzer |

## Files

- [`Drone_project.pdf`](Drone_project.pdf): full schematics and PCB layout (V2.0)
- `drone_mcu.SchDoc`, `drone_connectors.SchDoc`: Altium schematic sheets

## Authors

Mugesram K. and Kopithan M.
