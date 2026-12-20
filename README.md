# PaintME Rover

A mobile robotic system designed to automate paint
mixing and spray painting through a web-based control interface.

Developed as a hardware graduation project at
An-Najah National University in 2026 by a two-person team.

<p align="center">
  <img src="paintme-rover.png" alt="PaintME Rover" width="480">
</p>

<p align="center">
  <em>Prototype showcase — digitally enhanced photograph.</em>
</p>

## Project Overview

PaintME Rover combines embedded systems, robotics, mechanical design, and wireless communication in a single working prototype. The system allows users to select a paint color, control the robot remotely, and perform automated painting operations.

## Key Features

- Automatic CMY paint mixing using calibrated pump timings.
- Automated spray painting with vertical movement control.
- Remote navigation through a Wi-Fi control interface.
- Ultrasonic distance measurement and obstacle detection.
- Paint system cleaning and flushing.
- Real-time system status and emergency stop control.

## System Architecture

```mermaid
flowchart TD
    A[Web Control Interface] -->|Wi-Fi / REST API| B[ESP32]
    B <-->|UART| C[Arduino Mega]
    C --> D[Drive Motors]
    C --> E[Paint Mixing System]
    C --> F[Painting Mechanism]
    C <--> G[Ultrasonic Sensors]
```

The ESP32 manages wireless communication, while the Arduino Mega handles hardware control and sensor interactions.

## Technologies

| Category | Technologies |
| --- | --- |
| Microcontrollers | ESP32, Arduino Mega |
| Programming | Embedded C/C++, JavaScript |
| Web Interface | HTML, CSS, JavaScript |
| Communication | Wi-Fi, UART, REST APIs |
| Hardware | Motors, pumps, servos, ultrasonic sensors |

## Repository Contents

The repository currently contains the original browser-based control interface (`index.html`). The microcontroller firmware is not included yet.

Physical control requires a connection to the robot's hardware.

## Project Documentation

- [Technical Project Report (PDF)](Project-Report.pdf)
- [Project Presentation (PPTX)](Project-Presentation.pptx)

## Project Information

- **Project:** Hardware Graduation Project
- **University:** An-Najah National University
- **Department:** Computer Engineering
- **Year:** 2026
- **Development:** Two-person team
