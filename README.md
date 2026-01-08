# NetSim — Gameified Cybersecurity and Networking Simulator

**Learn networking, SOC operations, and defensive cybersecurity through realistic, hands-on simulations.**

---

## 🚀 Project Overview

NetSim is a browser-based cyber-range platform designed for learners to explore network security and defensive operations in a **gameified, interactive environment**.  
Learners interact with a **live, deterministic network simulation**, observe raw telemetry, investigate attacks, and apply security measures to complete mission objectives.  

NetSim bridges the gap between **theory and practice**, providing an experience similar to a real Security Operations Center (SOC).

---

## 🎯 Features

- **Event-driven Simulation Engine**: Every action and attack is processed as an event; time advances in discrete ticks.  
- **Mission-based Learning**: Multiple missions with defined network topologies, attack scenarios, and objectives.  
- **Post-Mission Analytics**: Timeline, indicators, alerts, and expert commentary for actionable learning.  
- **SOC-style Interface**: Multi-pane layout with network canvas, timeline, logs, alerts, and objectives.  
- **Attack Script Engine**: Modular and adaptive attack behaviors defined per mission.  
- **Zustand State Management**: Deterministic and reactive state for world, events, and simulation.  
- **Modern Tech Stack**: Built with React, Vite, TailwindCSS, and Framer Motion.  

---

## 🛠️ Tech Stack

| Layer                  | Technology                  |
|------------------------|-----------------------------|
| Frontend               | React + Vite               |
| Styling                | TailwindCSS                |
| State Management       | Zustand                    |
| Animations             | Framer Motion              |
| Simulation Engine      | Custom Event-driven Engine |

---

## 🏗️ Project Structure

NetSim/
├─ public/
│ ├─ icons/
│ ├─ images/
│ └─ fonts/
├─ src/
│ ├─ assets/
│ ├─ components/ # UI components (Timeline, Canvas, Panels)
│ ├─ pages/ # Pages: MissionStart, SimulationView, PostMissionAnalysis
│ ├─ simulation/ # Engine, pipeline, attack scripts
│ ├─ stores/ # Zustand stores
│ ├─ missions/ # Mission definitions (JSON)
│ └─ styles/ # Tailwind + global styles
├─ package.json
├─ vite.config.js
└─ README.md
