
# Cyber-Drift 3D | Mathematical 3D Perspective & Simulation Engine

**Cyber-Drift 3D** is an interactive, browser-based 3D arcade racing simulation engineered entirely from scratch using **HTML5 Canvas, CSS3, and Vanilla JavaScript (ES6+)**. Rather than relying on pre-built 3D frameworks (like Three.js or Unity), this project implements **custom 3D perspective projection mathematics**, **spatial coordinate transformations**, and **real-time depth sorting** directly on a 2D rendering pipeline.

---

## Academic Objective & Data Science Relevance
As a **Second-Year B.Tech Data Science student**, my objective behind developing this project was to apply foundational concepts of **Linear Algebra, Coordinate Geometry, Non-Linear Transformations, and Real-Time Telemetry Simulation** into a functional, zero-dependency web application. Mastering spatial projections and real-time state modeling builds a strong mathematical base for **Computer Vision, 3D Data Visualization, and Simulation Environments** in Data Science.

---

## Core Engineering & Mathematical Concepts

### 1. Non-Linear 3D Perspective Projection
To simulate spatial depth and a vanishing point at the horizon, 3D object coordinates (X, Z) are mapped onto a 2D screen plane using a non-linear perspective scaling curve:
- **Depth Factor (P):** Calculated as P = Z^1.6 to model realistic foreshortening as vehicles approach the camera.
- **Dynamic Scale (S):** Objects scale proportionally with depth (S = 0.12 + 0.88P), ensuring smooth spatial transitions from the horizon to the foreground.

### 2. Painter's Algorithm (Z-Buffer Depth Sorting)
In each animation frame (requestAnimationFrame), oncoming traffic entities are dynamically sorted based on their Z-depth coordinates so distant objects render prior to foreground vehicles, preventing visual overlap artifacts.

### 3. Real-Time Telemetry & State Machine
- **AABB / Lane-Z Intersection:** Evaluates lateral lane alignment alongside longitudinal Z-proximity thresholds (0.85 < Z < 0.96) for deterministic collision detection.
- **Progressive Velocity Telemetry:** Dynamically increments frame delta speed and transforms internal simulation parameters into real-time km/h HUD telemetry.

---

## System Architecture & File Structure
Cyber-Drift-3D/
|-- index.html      # Unified Engine: CSS3 Synthwave UI, HTML5 Canvas & JS Math Core
|-- README.md       # Technical Documentation, Mathematical Model & Roadmap

---

## Execution & Controls
1. **Live Web Deployment:** Accessible directly via the **GitHub Pages** live link without installation.
2. **Local Execution:** Clone or download the repository and open `index.html` in any modern web browser.
3. **Keyboard Interface:**
   - **Left / Right Arrow Keys:** Lateral lane-switching interpolation.
   - **Spacebar:** System state reset and simulation loop re-initialization.

---

## Future Data Science & Engineering Roadmap (Version 2.0)
- **Gameplay Telemetry & Analytics Dashboard:** Logging player reaction times, lane-switch frequency, and survival duration as JSON/CSV datasets for exploratory data analysis (EDA).
- **AI Autonomous Driving Agent:** Implementing a rule-based or Reinforcement Learning (RL) bot capable of dodging traffic autonomously.
- **Web Audio API Synthesizer:** Procedural engine sound generation using frequency-modulated oscillators.
- **Responsive Touch Controls:** Mobile browser compatibility.

---

*Developed as an independent B.Tech Data Science exploration in Mathematical Modeling, Computer Graphics & Web Technologies.*
