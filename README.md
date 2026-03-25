# 🏗️ IoT Orchestrator for Smart City Digital Twin (n8n & Agentic AI)

> **Part 2 of the Digital Twin PFE: The "Nervous System"**
> This repository showcases the orchestration layer of a Smart Parking Digital Twin. It uses **n8n** and **MQTT** to implement "Agentic AI" logic, synchronizing a high-fidelity physical simulation with a virtual dashboard.

## 🌐 System Architecture
The project follows a decoupled architecture where data flows bi-directionally between the physical simulation and the virtual replica.
![Architecture](./screenshots/architecture_diagram.png)

## ⚙️ Orchestration with n8n (The Brain)
I implemented three logic scenarios using **n8n** to manage real-time events. The workflows act as an "Agentic AI" layer, making decisions based on MQTT triggers:
- **Event Handling:** Capturing car entries/exits via MQTT Triggers.
- **Logic Execution:** Python and JavaScript nodes to process state data.
- **State Sync:** Real-time updates of the Digital Twin UI and the physical simulation.

![n8n Workflow](./screenshots/n8n_main_workflow.png)

## 📡 Simulation Environment: CupCarbon
The physical world is simulated using **CupCarbon**, a specialized IoT simulator. 
- **Node Integration:** Integration of multiple languages (Python, JS, C++, Node.js).
- **Radio Propagation:** Modeling of wireless sensor networks in an urban environment.
![CupCarbon](./screenshots/cupcarbon_simulation.png)

## 📁 Key Components
- **`/workflows-n8n`**: JSON exports of the 3 main management scenarios.
- **MQTT Implementation:** Uses a unified broker to handle `/car`, `/light`, `/action`, and `/status` topics.
- **Agentic Logic:** The workflow automatically switches behaviors based on the occupancy threshold (50%).

## 🛠 Tech Stack
- **Orchestration:** n8n (Low-code workflow automation).
- **Communication:** MQTT (EMQX Broker).
- **Simulation:** CupCarbon IoT Simulator.
- **Edge Logic:** Python & JavaScript (Code nodes).

---
*Developed by Lynda OUALLAM - Highlighting expertise in IoT Architecture & Automation.*