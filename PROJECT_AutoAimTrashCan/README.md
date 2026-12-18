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

## ⚙️ How It Works

1. **See:** a 60 fps, 130° wide-angle USB camera faces up from the bin. YOLOv8 Nano, trained on a bottle dataset labeled in Roboflow, finds the bottle in each frame on the Raspberry Pi 5.
2. **Predict:** using the bottle's movement between frames, the Pi aims for where it will be, not where it is (lead interception).
3. **Move:** the Pi sends a direction over USB serial to the ESP32, which drives four DC motors through two L298N drivers.
4. **Catch:** mecanum wheels let the bin strafe or move diagonally without turning first.

The Pi handles perception and decisions while the ESP32 handles motor timing, so motor control stays steady while the model runs.

## 📊 Results

In trials the robot consistently followed bottles thrown within the camera's view and reached the landing area in most throws at short to medium distances. Very fast throws showed small delays from processing time. The motors run on open-loop PWM for now; the encoders are fitted for closed-loop speed control next.

Full write-up: https://jesspadogdog.dev/projects/auto-aiming-trashcan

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

![System Architecture Block Diagram](images/BlockDiagram.jpg)

---

## 🎥 Demo Video

Watch the system in action (Field Trial & Object Interception):

[**▶️ Watch Project Demo (Google Drive)**](https://drive.google.com/file/d/1PsS4CEpTa-B2H_mSy0Z9364UCdxrWA-2/view?usp=sharing)