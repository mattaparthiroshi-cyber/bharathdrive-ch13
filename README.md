# CH-13: BharatDrive — Adaptive Path Planning & Collision Avoidance for Autonomous Vehicles on Unstructured Roads

> **Live Demo:** [https://mattaparthiroshi-cyber.github.io/bharathdrive-ch13/](https://mattaparthiroshi-cyber.github.io/bharathdrive-ch13/)  
> **SHORE Hackathon 2026** | Interactive Autonomous Driving Simulation & Multi-Sensor Perception HUD  
> **Repository:** [https://github.com/mattaparthiroshi-cyber/bharathdrive-ch13](https://github.com/mattaparthiroshi-cyber/bharathdrive-ch13)

**BharatDrive (CH-13)** is a lightweight, zero-build, single-page autonomous driving simulation built to demonstrate adaptive perception, irregular-trajectory prediction, and closed-loop collision-free path planning on **unstructured Indian roads** — completely in the browser with no backend or build toolchain required.

---

## 1. Problem Statement & Overview

Conventional autonomous driving stacks assume painted lane markings, signalized intersections, and rule-abiding homogeneous traffic. Indian urban roads break every one of those assumptions:

- **No painted lane markings** — cracked asphalt edges, worn tire ruts, and dusty dirt shoulders define drivable space dynamically.
- **Stray cattle** — slow, unpredictable animals meandering or pausing directly across active corridors.
- **Weaving auto-rickshaws** — agile three-wheelers cutting laterally across traffic without turn signals.
- **Parked pushcarts & roadside stalls** — encroaching static obstacles creating narrow bottlenecks and sensor occlusions.
- **Jaywalking pedestrians** — sudden crossings from behind stalls or pushcarts, often with mid-road hesitation.
- **Potholes & rain puddles** — uneven surface hazards requiring gentle swerving or speed moderation rather than hard braking.
- **Informal unsignalized merging** — cars, autos, and two-wheelers entering T-junctions from side roads without yielding.

**BharatDrive** solves this with a full **closed-loop autonomous navigation stack** running live inside an HTML5 Canvas dark HUD inspired by Waymo and Tesla FSD: multi-sensor perception (`Camera YOLOv8` + `360° LiDAR` + `Doppler Radar`), **Kalman-filter-style sensor fusion**, **2–4 second irregular-trajectory prediction fans**, a **dynamic local costmap & potential-field replanner**, a **safe emergency-stop supervisor (`HOLDING: PATH BLOCKED`)**, and **kinematic bicycle-model vehicle physics** with rotating front wheels.

---

## 2. How to Run Locally

No Node.js, Python server, bundler, or backend is required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/mattaparthiroshi-cyber/bharathdrive-ch13.git
   cd bharathdrive-ch13
   ```
2. Open **`index.html`** directly in **Google Chrome** (double-click the file, or drag it into a browser tab).
   - **Internet note:** Only needed to load **Tailwind CSS** via CDN (`cdn.tailwindcss.com`). All simulation, perception, physics, planning, charting, and rendering logic runs 100% locally in vanilla JavaScript.

**Keyboard Shortcuts:**
- `Space` — Play / Pause
- `S` — Step 1 physics frame
- `R` — Reset active scenario
- `1`–`5` — Switch directly between the 5 Indian traffic scenarios

---

## 3. Closed-Loop System Architecture

```text
+-----------------------------------------------------------------------------+
|                    UNSTRUCTURED INDIAN ROAD ENVIRONMENT                     |
|   No lane markings • Potholes • Pushcarts • Cattle • Autos • Pedestrians    |
+--------------------------------------+--------------------------------------+
                                       |
               Raw Scene Observations  |  (Occlusion + Weather Noise)
          +----------------------------+----------------------------+
          |                            |                            |
          v                            v                            v
+-------------------+       +---------------------+       +-------------------+
|  Camera (YOLOv8)  |       |  LiDAR (360° Scan)  |       |  Doppler Radar    |
|  70° FOV · 220px  |       |  56 Laser Rays      |       |  Velocity Vector  |
|  BBox + Conf %    |       |  Green/Red Hits     |       |  & Heading (m/s)  |
+---------+---------+       +----------+----------+       +---------+---------+
          |                            |                            |
          +----------------------------+----------------------------+
                                       |
                                       v
                +---------------------------------------------+
                |     Sensor Fusion (2D Kalman Tracker)       |
                |  Predict/Update (x, y, vx, vy, cov P)       |
                |  Labels: FUSED (multi) vs 1-SNS (single)    |
                +----------------------+----------------------+
                                       |
                                       v
                +---------------------------------------------+
                |    Irregular-Trajectory Prediction (2-4s)   |
                |  • Cattle/Ped: Wide uncertainty cones       |
                |  • Auto-Rickshaw: Curving weaving fans      |
                |  • Merging Veh: Directional turn cones      |
                +----------------------+----------------------+
                                       |
                                       v
                +---------------------------------------------+
                |  Dynamic Costmap & Potential-Field Planner  |
                |  • Goal Attractive Force (→ Green Zone)     |
                |  • Potholes (Medium Repulsion)              |
                |  • Dynamic Fans & Obstacles (High Cost)     |
                |  • Road Edges / Pushcarts (Boundary Cost)   |
                |  States: CRUISING | REPLANNING | YIELDING   |
                |          EMERGENCY STOP | GOAL REACHED      |
                +----------------------+----------------------+
                                       |
                           Target Speed & Steer Angle
                                       |
                                       v
                +---------------------------------------------+
                |   Vehicle Actuation (Bicycle-Model Loop)    |
                |  Position, heading, speed, yaw rate,        |
                |  rate-limited rotating front wheels, AEB,   |
                |  brake lights, blinkers, polite horn nudge  |
                +----------------------+----------------------+
                                       |
             Closed-Loop State Update  +-------> (Feeds back to Sensors & HUD)
```

---

## 4. Scenes & Indian Traffic Scenarios

### Two Unstructured Road Scenes
Both scenes feature zero painted lane markings, cracked asphalt edges, dusty dirt shoulders, roadside stalls (`Chai Stall`, `Sabzi`, `Kirana`, etc.), trees, a left **START** zone, and a right glowing green **GOAL** zone:

| Scene | Description |
|---|---|
| **Scene 1: Crowded Market Road** | Narrower unstructured corridor lined with parked pushcarts on both shoulders, potholes (with rainwater puddles), weaving green-and-yellow auto-rickshaws, jaywalking pedestrians, and stray cattle. |
| **Scene 2: Informal T-Junction** | Wider main corridor joined by an unmarked wide bottom road and a narrower top feeder alley where cars, scooters, and autos merge without traffic signals alongside stray cattle and pothole clusters. |

### Five Required Indian Traffic Scenarios
All 5 scenarios run in **both** scenes (10 unique scene × scenario combinations):

1. **Stray Cattle Crossing** — Two unpredictable stray cows slowly cross/linger inside the corridor, triggering wide uncertainty fans, cautious yielding, a polite visual horn nudge, and safe bypass/resume.
2. **Weaving Auto-Rickshaw** — Erratic three-wheelers weave laterally between gaps ahead of the Ego car with curving prediction fans and cooperative close-quarters maneuvering.
3. **Pothole Cluster** — Dense potholes across the center corridor force smooth S-curve navigation and speed moderation.
4. **Jaywalking Pedestrian** — Pedestrians step suddenly from the roadside/behind pushcarts into the Ego car’s path, including hesitation behavior mid-crossing.
5. **Informal Merging** — Scooters, cars, and autos enter from side roads without stopping or signaling.

---

## 5. Quick Verification Guide for Volunteers & Judges

Use this 2-minute checklist to evaluate every capability live:

1. **Playback & Scene Controls (Top Bar)**
   - Switch between **Scene 1: Crowded Market Road** and **Scene 2: Informal T-Junction**.
   - Click scenarios **1–5** (or press keys `1`–`5`) to verify all five traffic challenges.
   - Test **Play/Pause** (`Space`), **Step** (`S`), **Reset** (`R`), and speed multiplier (**`0.5x` / `1x` / `2x`**).
   - Watch the Ego vehicle's **front wheels rotate live** with the steering angle, plus headlights, brake lights, turn signals, and the floating speedometer/steering wheel cluster at bottom-left.

2. **Sensors & Perception Tab (Right Sidebar)**
   - Toggle **Clear / Dusty / Dusk** conditions to see sensor range, confidence, and headlight beam adjustments.
   - Flip the **4 independent ON/OFF switches** individually (works even while paused!):
     - **Camera (YOLOv8):** Translucent blue 70° / 220px forward cone + corner-bracket bounding boxes (`COW`, `AUTO`, `PEDESTRIAN`, `POTHOLE`, `PUSHCART`, `CAR`, `SCOOTER` + `%`).
     - **LiDAR (360° Rangefinder):** 56 translucent green rays terminating on obstacle/edge surfaces with bright **green** edge dots and **red** obstacle hit-points.
     - **Radar (Velocity Track):** Yellow velocity vector arrows showing heading and speed in `m/s`.
     - **Sensor Fusion (Kalman):** Lock-on reticles and the live **Fused Objects Detected** table (`Class`, `Dist (m)`, `Speed (m/s)`, `Sensors`, `Conf %`) distinguishing **`FUSED`** (multi-sensor, e.g., `CAM+LID+RAD`) vs. **`1-SNS`** (single sensor).
   - Also toggle **Prediction Fans**, **Planned Ribbon**, and **Risk Costmap** overlays via the sidebar or top-left canvas chips.

3. **Planning & Safety Tab (Right Sidebar)**
   - Observe the live **Safety Supervisor** badge (`CRUISING`, `REPLANNING`, `YIELDING`, `EMERGENCY STOP`, `GOAL REACHED`), Risk Index gauge, Min TTC, Min Clearance, and selected trajectory cost breakdown bars.
   - Watch the **glowing cyan curved ribbon** dynamically bend away from hazards while the **faint dashed red baseline path** marks the blocked nominal route with an `×` conflict marker.
   - Tune sliders live (**Max Cruise Speed**, **Safety Margin Buffer**, **Pothole Aversion**, **Driving Profile**, **Plan Lookahead**, **Polite Horn Nudge**).

4. **Interactive Hazard Drop (`+ Spawn Hazard`)**
   - On the bottom-right canvas toolbar, click **`+ Spawn Hazard`** for one-click spawning (**Stray Cow Ahead**, **Pothole Ahead**, **Pedestrian Cross**, or **2-Cow Block**), OR pick **`+Cow`**, **`+Pothole`**, or **`+Ped`** and click anywhere on the asphalt to inject live hazards mid-run.
   - **Tip for judges:** Use **`2-Cow Block`** (or drop 2 cows side-by-side) to trigger the pulsing red **`HOLDING: PATH BLOCKED`** HUD badge and confirm the car holds a safe emergency stop until the cows move aside!
   - Switch back to **`Inspect`** (or press `Esc`) to hover any actor for its live ID, speed, and clearance tooltip.

5. **Benchmark Report Tab & `◇ Architecture` Modal**
   - Review the **6 live telemetry cards**: **Replanning Latency (ms)** (measured per frame with `performance.now()`), **Current Speed (km/h)**, **Steering Angle (°)**, **Path Smoothness (%)** (from steering jerk), **Collision Count**, and **Scenario Progress (%)**, plus live sparkline traces.
   - Click **`▶ Run All 5 Scenarios Benchmark`** to execute all 5 scenarios headlessly and open the **Report Modal** showing `Status`, `Avg Latency (ms)`, `Smoothness (%)`, `Completion Time (s)`, and `Collisions`, with **`Copy Report Summary`**, **`Export CSV`**, and **`Export JSON`**.
   - Click **`◇ Architecture`** in the top bar for a visual closed-loop pipeline diagram (`Sensors → Kalman Fusion → Prediction → Costmap & Replanner → Vehicle Control ↺ Feedback`).

### Sample Verified Headless Benchmark Snapshot (Default Parameters)
| Scenario | Market Road | Informal T-Junction |
|---|---|---|
| 1. Stray Cattle Crossing | **PASS** • `3.75 ms` • `88%` • `16.8s` • `0` col | **PASS** • `1.53 ms` • `83%` • `14.5s` • `0` col |
| 2. Weaving Auto-Rickshaw | **PASS** • `2.17 ms` • `85%` • `15.8s` • `0` col | **PASS** • `0.91 ms` • `86%` • `14.2s` • `0` col |
| 3. Pothole Cluster | **PASS** • `1.73 ms` • `84%` • `18.8s` • `0` col | **PASS** • `1.07 ms` • `76%` • `16.3s` • `0` col |
| 4. Jaywalking Pedestrian | **PASS** • `1.66 ms` • `87%` • `23.7s` • `0` col | **PASS** • `0.86 ms` • `84%` • `14.6s` • `0` col |
| 5. Informal Merging | **PASS** • `2.38 ms` • `83%` • `16.9s` • `0` col | **PASS** • `0.86 ms` • `86%` • `14.3s` • `0` col |

---

## 6. Tech Stack & Repository Structure

- **Rendering & Simulation:** HTML5 Canvas (high-DPI DPR-aware with offscreen-cached procedural road textures)
- **Logic & Physics:** Vanilla JavaScript (ES6+, zero frameworks, zero build step)
- **UI & Styling:** Tailwind CSS (via CDN) with custom dark HUD CSS styling
- **Algorithms:** 2D Raycast LiDAR, Simulated YOLOv8 Detection Cone, 2D Constant-Velocity Kalman Sensor Fusion, Irregular Trajectory Prediction, Potential-Field + Lattice Rollout Planner, Kinematic Bicycle Model

```text
bharathdrive-ch13/
├── index.html    # Self-contained single-page app (UI, physics, sensors, fusion, prediction, planner, renderer)
└── README.md     # Project documentation, architecture diagram, and judge verification guide
```

Inside `index.html`, the JavaScript is cleanly organized into 9 commented logical sections:
1. Constants, Config & Math Helpers
2. Road Geometry, Scenes & 5 Indian Traffic Scenarios
3. Ego Vehicle — Kinematic Bicycle-Model Physics
4. Dynamic Traffic Agents
5. Multi-Sensor Perception & Kalman-Filter Fusion Engine
6. Irregular-Trajectory Prediction & Potential-Field Planner
7. Telemetry, Scoring & Headless 5-Scenario Benchmark Engine
8. High-DPI Offscreen Background & Top-Down HUD Renderer
9. Simulation Controller, HUD Binding & Sparkline Charts

---

## 7. Repository Link

**GitHub:** [https://github.com/mattaparthiroshi-cyber/bharathdrive-ch13](https://github.com/mattaparthiroshi-cyber/bharathdrive-ch13)
