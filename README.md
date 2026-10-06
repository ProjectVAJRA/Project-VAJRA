# Project Vajra: An Embodied AI 6-DOF Manipulator

Project Vajra is an advanced **Embodied AI framework** integrating Vision-Language-Action Models (VLMs) with a physical 6-DOF robotic arm. Operating on **ROS2** and **MoveIt2**, the system transitions from a vision-guided autonomous chess player into a semantic reasoning agent capable of open-ended physical manipulation.

---

## 🏗️ System Architecture

```text
[ User Prompt / Visual Input ] 
            │
            ▼
┌──────────────────────────────────────┐
│       VLM & LLM Brain (AI Node)      │ <── High-Level Semantic Reasoning
└───────────────────┬──────────────────┘
                    │ (Target Coordinates)
                    ▼
┌──────────────────────────────────────┐
│       MoveIt2 Motion Planner         │ <── Kinematics, Collision Checking,
└───────────────────┬──────────────────┘     & Trajectory Generation
                    │ (Joint Trajectories)
                    ▼
┌──────────────────────────────────────┐
│          ROS2 Hardware Control       │ <── Microcontroller Firmware
└──────────────────────────────────────┘
```

---

## 📅 Development Roadmap

### 📦 Phase 1: Simulation & Kinematics [ACTIVE]
- [ ] Model the 6-DOF robotic arm geometry in **URDF** format.
- [ ] Configure **MoveIt2** Setup Assistant for joint limits and collision matrices.
- [ ] Execute collision-free path planning inside **Rviz2 / Gazebo Sim**.

### 🤖 Phase 2: Computer Vision & Manipulation
- [ ] Build/Assemble the physical 6-DOF serial bus servo robotic arm.
- [ ] Calibrate eye-in-hand / eye-to-hand cameras using **OpenCV**.
- [ ] Integrate **Stockfish** engine for real-time vision-based chess manipulation.

### 🧠 Phase 3: Embodied AI Integration
- [ ] Deploy local/API-based **VLM (Vision-Language Model)** for object detection.
- [ ] Map semantic user text prompts to spatial trajectory target poses.
- [ ] Optimize edge-inference latency for real-time robotic adjustment.

---

## 🛠️ Repository Layout

* `/vajra_simulation`: ROS2 workspaces, Gazebo simulation environments, and URDF description files.
* `/vajra_moveit`: MoveIt2 configuration packages, custom planning pipelines, and kinematics solvers.
* `/vajra_ai`: Python-based inference nodes for VLM perception and LLM reasoning.
* `/vajra_hardware`: Microcontroller firmware (ESP32/STM32) and serial servo control drivers.
* `/docs`: Mathematical derivations, system blueprints, and architecture logs.

---

## 🚀 Getting Started

*(Instructions for cloning and building the ROS2 workspace will be populated as the codebase updates.)*

```bash
cd ~/ros2_ws/src
git clone https://github.com
cd ~/ros2_ws
colcon build --symlink-install
```

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
