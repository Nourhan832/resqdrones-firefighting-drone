# ResQDrones: Semi-Autonomous Firefighting Drone

[![Funding](https://img.shields.io/badge/TÜBİTAK-2209--A-C62828)](#recognition)
[![Project](https://img.shields.io/badge/Best%20Graduation%20Project-2024-D4A017)](#recognition)
[![Field](https://img.shields.io/badge/Robotics%20%7C%20Computer%20Vision%20%7C%20IoT-Engineering-2F6F73)](#system-overview)

**Development and Optimization of a Firefighting Drone with Fire Detection**

A senior design project by **Nourhan Hamze** and **Karim Al Zahabi**, supervised by **Prof. Yeşim Öniz** at Istanbul Bilgi University.

## Overview

ResQDrones is a semi-autonomous firefighting-drone prototype designed to detect fire, communicate alerts through an IoT system, and support delivery of a fire-extinguishing ball.

The project combined computer vision, embedded systems, cloud communication, mechanical design, structural simulation, manufacturing, control modeling, and physical flight testing into one integrated platform.

## Project objectives

- Design and manufacture a stable semi-autonomous firefighting drone.
- Detect fire using a YOLOv8 computer-vision model.
- Integrate flame and gas sensing with an IoT alert system.
- Develop a mechanical fire-extinguishing-ball delivery system.
- Validate structural components through simulation.
- Improve payload capacity, thrust-to-weight ratio, and flight endurance.
- Test the completed physical prototype under real flight conditions.

## System overview

### Fire detection

The vision pipeline used:

- YOLOv8 object detection
- A fire-image dataset prepared and managed through Roboflow
- Raspberry Pi
- PiCamera
- Python-based image processing
- Real-time fire localization using bounding boxes and confidence scores

### IoT alert architecture

The embedded alert system combined flame and gas sensors with the Raspberry Pi camera. When a sensor detected a possible fire event, the system captured an image and published the detection status through AWS IoT Core using MQTT communication.

### Mechanical design and manufacturing

The drone structure and firefighting mechanism were designed iteratively to improve stability, payload integration, and manufacturability. Custom components were modeled and produced using 3D printing, followed by physical assembly and calibration.

### Simulation and control

The engineering workflow included:

- SolidWorks for mechanical design
- ANSYS structural simulations for the arm, frame, and landing-leg assemblies
- MATLAB/Simulink for system modeling
- Mission Planner for flight configuration and testing
- Material evaluation involving aluminum alloy, carbon fiber, PLA, and plexiglass

### Prototype validation

The completed system underwent:

- Motor thrust testing
- Real-time payload measurement
- Thrust-to-weight calculations
- Battery and flight-time calculations
- Fire-detection testing
- Multiple physical flight tests

The final design achieved a **thrust-to-weight ratio of approximately 1.97**. Theoretical calculations estimated a flight duration of approximately **28.7 minutes** under the evaluated configuration.

## Joint contribution

Nourhan Hamze and Karim Al Zahabi jointly developed the project, collaborating across:

- System architecture and engineering design
- YOLOv8 fire-detection integration
- Raspberry Pi and camera implementation
- Sensor and AWS IoT communication
- CAD design and mechanical assembly
- ANSYS and Simulink modeling
- Manufacturing and hardware integration
- Calibration, thrust measurement, and flight testing
- Technical documentation and project presentation


## Drone videos playlist

[![Scan the QR code to open the ResQDrones video playlist](assets/drone-videos-playlist-qr.png)](https://www.youtube.com/playlist?list=PLRzBk2pJOBsqiwI6xcmGZ6sox44zTUHjG)

Scan or click the QR code to view the project flight and testing videos.

## Recognition

- **TÜBİTAK 2209-A Research Project Funding Recipient**
- **Best Graduation Project**
- Completed as the MECA 491/492 Senior Design Project at Istanbul Bilgi University

## Limitations and future work

The prototype demonstrated successful fire detection, IoT communication, assembly, and flight. Future development could include:

- Synchronizing detection, alerting, and firefighting actions during flight
- Improving the fire-extinguishing-ball release mechanism
- Integrating an onboard display for Raspberry Pi status monitoring
- Replacing selected prototype materials with more durable alternatives
- Expanding autonomous navigation and mission-planning capabilities
- Conducting controlled fire-response trials under formal safety protocols

## Repository scope

This repository is a public engineering showcase. It intentionally contains **no source code, trained models, datasets, cloud credentials, internal configuration files, or complete implementation pipeline**.
