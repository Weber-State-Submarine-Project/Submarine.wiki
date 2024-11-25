# Introduction

This page provides an overview of all pinout diagrams used in the project, detailing the connections between various hardware components within the system.

---

## Overview

![Overview_Pinout drawio_V2 0](https://github.com/user-attachments/assets/da785f88-1b01-4ef8-af84-ae8194a0fbf6)  
**Description**: This diagram gives a high-level overview of the entire system's wiring. It highlights the interconnections between the Raspberry Pi, motors, sensors, and power distribution to ensure a clear understanding of the complete setup.

---

## ESC (PWM to Motors / I2C to Pi5)

![ESC_Pinout drawio_V1 3](https://github.com/user-attachments/assets/2203b2d5-46db-4ee3-bbe5-b737a8598d4b)  
**Description**: This pinout diagram details the connections for the ESCs (Electronic Speed Controllers) that control the motors. It includes the PWM connections for motor control and the I2C communication lines connecting the ESCs to the Raspberry Pi 5.

---

## Sonar Sensors (UART)

![Sonar_Pinout_V1 2 drawio](https://github.com/user-attachments/assets/bf3b9b18-898f-4909-a80e-650491b3ac5e)  
**Description**: This diagram outlines the UART connections for the sonar sensors. It specifies the wiring for power, ground, and communication lines, ensuring proper data flow between the sensors and the Raspberry Pi.

---

### I2C Timing Characteristics

| **Parameter**                | **Symbol** | **Conditions**         | **Min** | **Max** | **Unit** |
|------------------------------|------------|------------------------|---------|---------|----------|
| SCL clock frequency          |            |                        |         | 400     | kHz      |
| SCL high period              | t_high     |                        | 0.6     |         | μs       |
| SCL low period               | t_low      |                        | 1.3     |         | μs       |
| Rise time for SCL and SDA    |            | 10pF < Cb < 400pF      | 20+0.1Cb|         | ns       |
| Fall time for SCL and SDA    |            | 10pF < Cb < 400pF      | 20+0.1Cb|         | ns       |
| SDA setup time               | t_su       |                        | 0.1     |         | μs       |
| SDA hold time                | t_h        |                        | 0       |         | μs       |
| Hold time for start condition| t_hst      |                        | 0.6     |         | μs       |
| Setup time for a stop condition | t_susp  |                        | 0.6     |         | μs       |
| Idle time between accesses   | t_bf       |                        | 1.3     |         | μs       |

---

## Adafruit Orientation Sensor (I2C)

![Orientation_Pinout_V2 0 drawio](https://github.com/user-attachments/assets/da7ae79d-92cb-4520-a05a-de3a8f891ac8)  
**Description**: This pinout diagram shows the connections for the Adafruit BNO085 orientation sensor. It includes the I2C communication lines, power, and ground connections required to interface with the Raspberry Pi for precise orientation data.
