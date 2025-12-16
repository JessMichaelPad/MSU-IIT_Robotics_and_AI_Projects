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

## 📐 System Architecture

Below is the high-level block diagram illustrating the connections between the Power, Perception (Raspberry Pi), and Action (ESP32) subsystems.

![System Architecture Block Diagram](`images/Block Diagram.png`)

---

## 🎥 Demo Video

Watch the system in action (Field Trial & Object Interception):

[**▶️ Watch Project Demo (Google Drive)**](https://drive.google.com/file/d/1PsS4CEpTa-B2H_mSy0Z9364UCdxrWA-2/view?usp=sharing)