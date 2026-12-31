# `SIVA-EIE-27` — Sivasankaran G

**Electronics & Instrumentation Engineering · Embedded Systems · ROS 2 Robotics · Digital Twins**

[![Portfolio](https://img.shields.io/badge/Portfolio-0F766E?style=flat-square&logo=vercel&logoColor=white)](https://sivasankaranportfolio-chi.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1F2937?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sivasankaran-g-)
[![Email](https://img.shields.io/badge/Email-B45A27?style=flat-square&logo=gmail&logoColor=white)](mailto:Sivasankaran.eie1@gmail.com)

> [!NOTE]
> **Active Status:** Final-year B.Tech. EIE @ Puducherry Technological University (`2023–2027`).  
> Open to **Embedded Systems, Firmware, Robotics, and Hardware-in-the-Loop (HIL)** roles & research collaborations.

---

### 1. Device Specifications

```yaml
part_number: SIVA-EIE-27
location:    Puducherry, India
degree:      B.Tech Electronics & Instrumentation Engineering (PTU)
focus:
  - Industrial digital twins & predictive fault diagnostics
  - Autonomous robotics (ROS 2, EKF state estimation, 2D SLAM)
  - Embedded hardware, multi-sensor DAQ & HIL validation
  - RF planar microstrip patch antennas & engineering web tools
operating_principle: >
  Simulate accurately, verify on real hardware, close the loop.
```

---

### 2. Application Circuits (Selected Work)

| Module | System Summary | Primary Stack |
| :--- | :--- | :--- |
| **[IntelliPump Twin](https://sivasankaranportfolio-chi.vercel.app/)** | AI digital twin & relay trip protection for a 230 V AC, 0.5 HP pump | `ESP32` `MQTT` `FastAPI` `XGBoost` `Three.js` |
| **OpenFetch-HIL** | Sim-to-hardware mobile robot with EKF, 2D SLAM & MCU HIL bridge | `ROS 2 Jazzy` `Gazebo` `STM32` `Arduino` |
| **[VoltBench](https://github.com/sivasankaran276/voltbench)** | Browser electronics lab (`v1.3.0`) with 4-mode DMM & BOM export | `Next.js` `TypeScript` `Tailwind CSS` |
| **[Frontier Fetch-Bot](https://github.com/sivasankaran276/fetchbot_ws)** | Autonomous frontier exploration with Nav2 & behavior trees | `ROS 2 Humble` `SLAM Toolbox` `Nav2` `py_trees` |
| **[e-Yantra Niti Vahan](https://github.com/sivasankaran276/eyrc-2026-27-niti-vahan)** | Autonomous lane tracking, sign/obstacle vision & ArUco parking | `CoppeliaSim` `Python` `OpenCV` `PID` |
| **[TriSync](https://github.com/sivasankaran276/TriSync_intelligent_load_monitoring_system)** | Multi-sensor load & condition monitoring with live waveforms | `LabVIEW` `DAQ` `Python` |

<details>
<summary><strong>Inspect Bench Notes & Hardware Architecture</strong></summary>

<br/>

- **IntelliPump Twin (Hardware-to-Cloud Loop):** `ESP32-WROOM-32` reading `MPU6050` (vibration, I2C), `DS18B20` (temperature), `WCS1700` (current), and `ZMPT101B` (voltage), driving an active-LOW protection relay (`GPIO 26`). Streams over `MQTT` to a `FastAPI` + `XGBoost` fault engine and a `Three.js` twin. Preparing manuscript for **IEEE CoDIT 2027**.
- **OpenFetch-HIL (Sim-to-Silicon Pipeline):** 5-state differential-drive Extended Kalman Filter and Cartographer 2D SLAM in `ROS 2 Jazzy` / `Gazebo Harmonic`, bridging telemetry and motor commands to `STM32 Nucleo-F446RE` and `Arduino Uno R3`.
- **VoltBench (`v1.3.0`):** Interactive circuit verification, 4-mode digital multimeter with continuity audio, power budget calculator, guided lab campaigns, and clean BOM export.

</details>

---

### 3. Supported Interfaces & Stack

- **Embedded & RF**  
  <kbd>ESP32</kbd> <kbd>STM32</kbd> <kbd>Arduino</kbd> <kbd>Embedded C/C++</kbd> <kbd>KiCad</kbd> <kbd>CST Studio Suite</kbd> <kbd>LabVIEW</kbd> <kbd>PLC / DCS</kbd>
- **Robotics & Simulation**  
  <kbd>ROS 2 Humble / Jazzy</kbd> <kbd>Gazebo</kbd> <kbd>RViz</kbd> <kbd>Nav2</kbd> <kbd>CoppeliaSim</kbd> <kbd>OpenCV</kbd> <kbd>MATLAB</kbd>
- **Edge-to-Cloud & ML**  
  <kbd>Python</kbd> <kbd>FastAPI</kbd> <kbd>MQTT</kbd> <kbd>Scikit-learn</kbd> <kbd>XGBoost</kbd> <kbd>PostgreSQL</kbd>
- **Web & Tooling**  
  <kbd>TypeScript</kbd> <kbd>Next.js</kbd> <kbd>Three.js</kbd> <kbd>Ubuntu Linux</kbd> <kbd>Git</kbd> <kbd>Blender</kbd>

---

### 4. Field History (Internships)

| Role | Organization | Technical Scope |
| :--- | :--- | :--- |
| **Research Intern** | NITTTR, Chennai | UAV flight controller analysis; IMU, GPS & ultrasonic sensor interfacing |
| **Research Intern** | DIAT (DRDO), Pune | Planar microstrip patch antenna & array design and simulation in CST Studio |
| **In-Plant Intern** | Welcord Components | PCB assembly, continuity/functional testing & board-level fault diagnostics |

---

### 5. Active Bench Log

```diff
+ Drafting IEEE CoDIT 2027 paper on AI-enabled industrial pump digital twins
+ Building OpenFetch-HIL (ROS 2 Jazzy + STM32 Nucleo-F446RE + Arduino Uno R3)
+ Preparing for GATE 2027 (Instrumentation) & BARC OCES
! Check pinned repositories below for source code, workspaces & demos
```

---

<sub>Interactive project playgrounds live at [sivasankaranportfolio-chi.vercel.app](https://sivasankaranportfolio-chi.vercel.app/) · Direct inquiries to [Sivasankaran.eie1@gmail.com](mailto:Sivasankaran.eie1@gmail.com)</sub>
