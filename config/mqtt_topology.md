# 📡 MQTT Topic Topology: CupCarbon Integration

This document defines the communication standard used to synchronize the **CupCarbon IoT Simulator** with the orchestration layer (n8n) and the Reinforcement Learning agent.

### 1. Simulated Vehicle Presence
- **Topic:** `lynda/cupcarbon/realparking/car`
- **Format:** `floor:spot:status` (e.g., `1:23:1`)
- **Role:** Commands **CupCarbon** to display or remove a vehicle icon on a specific node representing a parking spot.

### 2. Infrastructure Guidance Control
- **Topic:** `lynda/cupcarbon/realparking/light`
- **Format:** `floor:spot:status` (e.g., `1:23:0` for OFF, `1:23:2` for RED)
- **Role:** Remotely controls the state of the **simulated LED sensors in CupCarbon**. This is the key lever for energy optimization.

### 3. Simulation Event Triggers
- **Topic:** `lynda/cupcarbon/realparking/action`
- **Format:** `0` (Vehicle Exit) or `1` (Vehicle Entry)
- **Role:** Published by **CupCarbon** or an external controller to trigger the n8n orchestration logic and the RL Agent's decision loop.

### 4. Digital Twin State Sync
- **Topic:** `lynda/cupcarbon/realparking/status`
- **Format:** 150-character string (Representing the real-time state of the 150 nodes)
- **Role:** Ensures the external "Brain" has a perfect image of the **CupCarbon environment** to make optimal load-balancing decisions.