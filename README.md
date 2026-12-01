# Reaction Wheel Pendulum

A self-balancing Reaction Wheel Pendulum built to practice mechanical design, real-time embedded control loops, and dynamic stabilization as a foundation for legged and humanoid robotics.

<!-- Drop a SolidWorks render or test video/GIF here! --><img width="814" height="1177" alt="cad-preview" src="https://github.com/user-attachments/assets/b79b273b-6a5a-4f0b-978f-6d321a6469e5" />

![CAD Assembly](media/cad-preview.png)

## Project Status
- [x] Initial CAD design (220mm arm, flywheel, electronics mounts)
- [ ] Torque & inertia verification (5° lean recovery)
- [ ] 3D printing & mechanical assembly
- [ ] IMU sensor fusion & angle reading
- [ ] Closed-loop PID / LQR balancing

## Hardware Stack
* **Microcontroller:** Raspberry Pi Pico (RP2040)
* **IMU:** MPU-6050 *(or BNO085)*
* **Actuator:** Brushless DC (BLDC) Motor + Motor Driver / ESC
* **Pivot:** 608 ball bearings (degreased and lightly oiled)
* **Frame & Flywheel:** 3D-printed / laser-cut structure (SolidWorks)

## Key Mechanical Design Decisions
* **High Center of Mass (220mm arm):** A taller pendulum falls more slowly, giving the control loop and motor more time to react.
* **Rim-Weighted Flywheel:** Mass is concentrated at the outer rim to maximize mass moment of inertia while keeping total weight low.
* **Zero Pivot Cable Drag:** Mounting the RP2040, IMU, motor driver, and battery directly on the swinging arm prevents wires from crossing the 608 base bearings.
* **Top-Mounted IMU:** Placing the sensor near the top of the arm maximizes linear acceleration readings during a tilt.

## Control Strategy
* **Sensor Fusion:** Complementary / Kalman filter to combine accelerometer and gyroscope data into a clean pitch angle.
* **Stabilization:** Starting with a PID controller, with plans to upgrade to a state-space LQR controller to manage both pendulum angle and wheel speed saturation.

## Repository Structure
* `/cad` — SolidWorks parts, assemblies, and STEP/STL files
* `/code` — RP2040 firmware for IMU reading and control loops
* `/media` — CAD renders, build photos, and test clips

## Build Log & Notes
* **[Date]:** Set up repository and uploaded initial SolidWorks CAD assembly.
