# 3-Link Planar Kinematics Simulation

**Overview**
An interactive web-based simulation of a 3-DOF (Degree of Freedom) robotic arm. It demonstrates both Forward Kinematics (manual control) and Inverse Kinematics (calculating angles to reach a specific coordinate).

**Solution Logic**
* **Inverse Kinematics:** Implements an **Analytical Geometric Solution** rather than iterative descent. It ensures precision by mathematically solving the triangle formed by the links.
* **Math Strategy:**
    1.  **Wrist Decoupling:** Calculates the "wrist" position ($x_w, y_w$) by subtracting the last link length from the target vector.
    2.  **Triangulation:** Applies the **Law of Cosines** to derive the elbow angle ($\theta_2$) based on the distance to the wrist.
    3.  **Base Calculation:** Uses `Math.atan2` to determine the base angle ($\theta_1$) and orientation ($\theta_3$).
* **Limitations:** The algorithm strictly operates in a 2D plane. It assumes a **radial orientation** (the arm always points straight outward toward the target) and cannot solve for targets outside the total physical length ($L_1 + L_2 + L_3$).

**Tech Stack**
* Vanilla JavaScript (ES6+)
* HTML5 Canvas API (for vector rendering)
* CSS Flexbox