# Dynamic Modeling and Control of a Rotary Inverted Pendulum ⚖️🔄

A mathematical modeling and control simulation project designed to stabilize a rotary inverted pendulum (SRV-02 system). The project compares classical and modern control techniques to maintain the pendulum's upright unstable equilibrium.

This project was developed using **MATLAB & Simulink** for the **Modern Control System** course at **Addis Ababa Science and Technology University (AASTU)**.

## 🎯 Project Overview
The inverted pendulum is a classic nonlinear, inherently unstable system. The objective of this project is to derive the mathematical model of the system using Euler-Lagrange equations, linearize it around the upright equilibrium point to create a state-space representation, and design controllers to balance it.

We designed, simulated, and compared three distinct control strategies:
1. **2-Degree-of-Freedom (2DOF) PID Controller** (Classical Control)
2. **Full State Feedback (FSF) via Pole Placement** (Modern Control)
3. **Linear Quadratic Regulator (LQR)** (Optimal Control)

## 🛠️ Software & Tools
* **Development Environment:** MATLAB & Simulink
* **File Types:** Simulink Models (`.slx`), MATLAB Scripts (`.m`)

## ⚙️ Mathematical Modeling & State-Space
The system dynamics were derived by calculating the Kinetic and Potential energies of the hub and pendulum. After linearization, the system is represented by the state-space matrices:
* **States ($x$):** $[\theta, \alpha, \dot{\theta}, \dot{\alpha}]^T$ (Hub Angle, Pendulum Angle, Hub Velocity, Pendulum Velocity)
* **Controllability & Observability:** The system was mathematically verified to be fully controllable and fully observable (Rank 4). A Luenberger observer was designed for unmeasured states.

## 📊 Control Strategies & Results
Based on unit step responses, the controllers were evaluated for rising time, settling time, and overshoot:
* **2DOF PID:** Managed to stabilize the system in simulation but proved highly sensitive to parameter changes (less robust).
* **Full State Feedback (FSF):** Improved robustness and responsiveness but introduced larger overshoot (16.8%) and a longer settling time (1.24s).
* **Linear Quadratic Regulator (LQR):** **[Best Performance]** By minimizing a quadratic cost function (tuning Q and R matrices), the LQR controller achieved the fastest settling time (0.39s), lowest overshoot (2.5%), and negligible steady-state error.

## 🚀 How to Run the Simulation
1. Clone this repository to your local machine.
2. Open **MATLAB**.
3. *Important:* Run the initialization MATLAB script (`.m` file) first to load the system parameters (A, B, C, D matrices) and control gains (K, L) into the MATLAB workspace.
4. Open the Simulink model (`.slx`).
5. Click the **Run** button in Simulink.
6. Open the Scope blocks to view the real-time stabilization of the Pendulum Angle ($\alpha$) and Hub Angle ($\theta$).

## 📸 System Block Diagrams & Results
*(Drag and drop your Simulink Block Diagram and LQR Step Response graphs here!)*

## 👥 Done By
**Addis Ababa Science and Technology University (AASTU)**  
*College of Engineering | Dept. of Electromechanical Engineering*

* **Desalegn Lulie**
