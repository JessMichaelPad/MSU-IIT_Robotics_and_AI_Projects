# Autonomous Interception Robot (AI-Powered Trash Can)

An autonomous robotic system capable of tracking, predicting, and intercepting free-falling objects in real-time using computer vision and holonomic movement.

---

## 🎯 Project Purpose

The primary goal of this project is to develop a closed-loop robotic system that integrates **Edge AI** with **Real-Time Kinematics**. Unlike traditional line-following or obstacle-avoidance robots, this system is designed to react to dynamic, airborne targets. 

By combining a **YOLOv8** object detection model with a **holonomic mecanum drive train**, the robot detects a thrown object, predicts its landing trajectory, and successfully positions itself underneath to "catch" the target before it hits the ground. This serves as a proof-of-concept for high-speed automated retrieval systems and autonomous defense mechanisms.

---

## 🛠 Technologies Used

### Hardware
* **Edge Computing:** Raspberry Pi 5 (8GB RAM)
* **Microcontroller:** ESP32 Development Module
* **Actuation:** 4x DC Motors with Encoders (driven by L298N)
* **Locomotion:** Mecanum Wheels (Holonomic Drive)
* **Vision:** USB Webcam (Top-facing configuration)
* **Power:** 3S LiPo Battery with Buck Converter (12V → 5V)

### Software
* **Languages:** Python (Logic/CV), C++ (Firmware)
* **Computer Vision:** OpenCV, YOLOv8 Nano (Ultralytics)
* **Dataset Management:** Roboflow
* **Communication:** PySerial (UART over USB)

---

## 👥 Proponents

* **Leader:** Jess Michael Padogdog
* **Members:**
    * Jane Getungo
    * James Batucan
    * Eilex Jan Puno

---

## 📐 System Architecture (Block Diagram)

Below is the high-level architecture of the system.

> **How to display this diagram:**
> GitHub supports **Mermaid** graphs natively. You do not need to upload an image file. simply copy the code block below exactly as it is, and GitHub will automatically draw the diagram for you in the README.

```mermaid
graph LR
    %% --- STYLING ---
    classDef container fill:#ffffff,stroke:#000000,stroke-width:2px,stroke-dasharray: 5 5;
    classDef unit fill:#f0f4f8,stroke:#2c3e50,stroke-width:2px;
    classDef component fill:#ffffff,stroke:#2c3e50,stroke-width:1px;
    classDef io fill:#dbeafe,stroke:#2c3e50,stroke-width:2px;

    %% --- 1. INPUT ---
    subgraph Input_Zone ["PERIPHERALS (INPUT)"]
        Camera[USB Webcam]:::io
    end

    %% --- 2. EDGE UNIT ---
    subgraph Edge_Unit ["EDGE COMPUTING UNIT (RASPBERRY PI 5)"]
        direction TB
        CV_Engine[Inference Engine:<br>YOLOv8 Nano]:::component
        Logic[Logic Controller:<br>Python Trajectory Calc]:::component
        Camera -->|Raw Video| CV_Engine
        CV_Engine -->|Coordinates| Logic
    end

    %% --- 3. CONTROL UNIT ---
    subgraph Control_Unit ["CONTROL UNIT (ESP32)"]
        direction TB
        Firmware[Firmware (C++):<br>Mecanum Mixing Alg]:::component
        Logic == UART Serial<br>'FL', 'STOP' ==> Firmware
    end

    %% --- 4. OUTPUT ---
    subgraph Output_Zone ["PERIPHERALS (OUTPUT)"]
        direction TB
        Driver[L298N Drivers]:::io
        Motors[DC Motors + Encoders]:::io
        Firmware -->|PWM Signals| Driver
        Driver ==>|High Current| Motors
    end

    %% --- Apply Styles ---
    class Input_Zone,Output_Zone container;
    class Edge_Unit,Control_Unit unit;