# BCA191 - Course Activities & Simulations

## Overview
This repository serves as a centralized collection of laboratory exercises, source code, and interactive simulations developed for the **BCA191** course. The projects focus on implementing fundamental concepts in **Robotics**, **Artificial Intelligence**, and **Control Systems** using web technologies and embedded systems.

## Repository Structure

| Project Directory | Activity Name | Description | Tech Stack |
| :--- | :--- | :--- | :--- |
| **/A-Star-Pathfinding** | **A* Search Simulation** | An interactive grid-based pathfinding visualizer using the A* algorithm and Manhattan distance heuristic. | JS, Tailwind, HTML |
| **/Robot-Kinematics** | **3-Link Planar Kinematics** | A forward and inverse kinematics simulation for a 3-degree-of-freedom (3-DOF) robotic arm. | JS, HTML Canvas, CSS |
| **/Autonomous-Interceptor** | **Autonomous Interception Robot** | A hardware-based closed-loop system capable of tracking and catching free-falling objects in real-time. | Python (YOLOv8), C++ (ESP32), RPi 5 |

---

## Featured Projects

### 1. 3-Link Planar Kinematics
This project simulates the control of a robotic arm with three rotational joints in a 2D plane. It bridges the gap between mechanical theory and software implementation.

**Key Features:**
* **Forward Kinematics:** Allows manual adjustment of three joint angles ($\theta_1, \theta_2, \theta_3$) to compute the precise End-Effector position $(x, y)$.
* **Inverse Kinematics:** Implements an analytical solution. Users input a target $(x, y)$ coordinate, and the system calculates the required joint angles to reach that point.
* **Math Implemented:** * Trigonometry for link vector calculation.
    * Law of Cosines for calculating inner joint angles.
    * `Math.atan2` for precise quadrant-aware angle orientation.

### 2. A* Path Planning Simulation
An implementation of the A* (A-Star) search algorithm, widely used in autonomous robot navigation and game development for finding the shortest path between nodes.

**Key Features:**
* **Interactive Grid:** A dynamic UI allowing users to drag the Goal node and toggle obstacles (walls) by clicking cells.
* **Visualized Search:** Uses asynchronous JavaScript to animate the exploration process, visually distinguishing between the "Open List" (candidates) and "Closed List" (evaluated nodes).
* **Heuristic Optimization:** Utilizes the **Manhattan Distance** heuristic ($h = |x_1 - x_2| + |y_1 - y_2|$) specifically optimized for 4-directional grid movement.

### 3. Autonomous Interception Robot
A capstone hardware integration project combining Edge AI with real-time kinematics. The robot uses computer vision to detect a thrown object, predicts its landing trajectory, and uses holonomic motion to position itself underneath the target.

**Key Features:**
* **Edge AI Inference:** Runs **YOLOv8 Nano** on a Raspberry Pi 5 to detect objects at high frame rates.
* **Dual-Controller Architecture:** Separates high-level logic (Python/Pi) from low-level motor control (C++/ESP32).
* **Holonomic Drive:** Uses **Mecanum wheels** to move in any direction (strafe/diagonal) without rotating, minimizing interception time.
* **Predictive Algorithms:** Implements velocity-based "Lead Interception" to drive toward where the object *will be*, not just where it *is*.

---

## How to Run

### For Web Simulations (Pathfinding & Kinematics):
These activities are client-side web applications and do not require a backend server.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/BCA191-Activities.git](https://github.com/your-username/BCA191-Activities.git)
    ```
2.  **Navigate to the activity folder:**
    ```bash
    cd Robot-Kinematics
    # or
    cd A-Star-Pathfinding
    ```
3.  **Launch:**
    Simply open the `index.html` file in any modern web browser (Chrome, Firefox, Edge).

### For the Autonomous Robot (Hardware):
*Please refer to the `README.md` inside the `/Autonomous-Interceptor` directory for specific hardware wiring diagrams, Python dependency installation (`requirements.txt`), and ESP32 firmware flashing instructions.*

## Author
**Jess Michael S. Padogdog**
BCA191