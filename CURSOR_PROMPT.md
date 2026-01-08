# NetSim Project Context — AI Generation Rules

This file contains the authoritative context for the NetSim project, a **browser-based, gameified cybersecurity and networking simulator** for learners.

All AI code generations must strictly follow this context.

---

## 1. Project Purpose

NetSim allows learners to:

- Observe a live, deterministic network simulation
- Receive raw telemetry (logs, packets, alerts)
- Detect and respond to attacks
- Learn networking, defensive cybersecurity, and SOC workflows

The simulation must be realistic, deterministic, and educational. Learners **infer attacks** from data; no magic detection is allowed.

---

## 2. Core Architecture Rules

- **Event-driven engine**: All state changes originate from events.
- **Simulation engine (/src/simulation)**:
  - Processes ticks and events
  - Runs attack scripts
  - Updates world state
- **UI components (/src/components)**:
  - Observe state only via Zustand stores
  - Must not mutate engine or world state directly
- **Zustand stores (/src/stores)**:
  - `worldStore.js` — network topology and host state
  - `eventStore.js` — all simulation events
  - `missionStore.js` — mission objectives and progress
  - `simulationStore.js` — engine runtime state
  - `uiStore.js` — interface state (selected nodes, view options)
- **Missions (/src/missions)**:
  - JSON-defined topology, attacks, traffic, objectives, scoring
  - Extendable without modifying engine
- **Folder separation** is strict — no mixing UI, simulation, or mission data

---

## 3. Event Pipeline

Raw Event → Normalized Event → Indicators → Correlation → Alerts

yaml
Copy code

- Learner actions are **events**, not direct state mutations
- Attacker actions are defined in **mission attack scripts**
- All state updates must flow through this pipeline

---

## 4. Tech Stack

- React + Vite
- TailwindCSS
- Zustand
- Framer Motion
- JSON for missions and attack scripts

---

## 5. UI / UX Guidelines

- SOC-style multi-pane layout:
  - Network Canvas (visualize nodes and traffic)
  - Timeline (events)
  - Logs Panel
  - Alerts Panel
  - Mission Objectives
- UI reflects **state changes**, never fakes events or outcomes
- Learners must infer attacks and detect anomalies

---

## 6. Coding Standards

- Modular, composable functions
- Professional, descriptive naming
- Comments explain *why*, not *what*
- No global mutable state outside stores
- No hardcoded outcomes or “magic” detection
- Code must be deterministic and interview-defensible

---

## 7. Post-Mission Analytics

- Provides a timeline of all events, indicators, alerts, and learner actions
- Shows objectives and scoring
- Includes senior analyst commentary for learning
- Supports replay and “what-if” exploration

---

## 8. Absolute Prohibitions

- No UI logic in simulation engine
- No magic detection or scripted learner hints
- No hardcoded attack outcomes
- No breaking folder structure or separation of concerns

---

## 9. AI Generation Instructions

When generating any code, mission, or UI:

1. Read this file first.
2. Follow **all rules and structure** exactly.
3. If an architectural decision is required, explain it before coding.
4. Keep all code **modular, realistic, and deterministic**.
5. Respect mission extensibility and SOC-style realism.

This file is the **single source of truth** for all NetSim development.
