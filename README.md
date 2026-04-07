# Sovereign Form Benchmark Suite 🧬

A high-fidelity, multi-architecture "Torture Test" environment for autonomous form-filling agents and QA automation frameworks. Designed to simulate the complexities, legacy behaviors, and security traps of official government portals.

## 🚀 Live Demo
Access the Benchmark Suite here: **[Your GitHub Pages Link]**

---

## 🏛️ Architecture Overview

This suite provides two distinct environmental models to test the robustness of automation agents:

### 1. Level 1: SPA Challenge (`spa.html`)
- **Type**: Single Page Application.
- **Complexity**: Moderate.
- **Target**: Focuses on **DOM Mutation Sensing**. 
- **Behavior**: Steps are toggled via CSS/JS without page reloads. The agent must detect when a section becomes visible and re-scan the context.

### 2. Level 2: Supreme MPA Challenge (`mpa.html`)
- **Type**: Multi-Page Application Simulator.
- **Complexity**: Extreme.
- **Target**: Focuses on **Cold Start Detection**.
- **Behavior**: Every "Next" click triggers a **Full Browser Reload**. The agent's memory is wiped on every step transition, requiring persistent storage or rapid re-detection.

---

## 🏗️ Torture Zones (Challenges)

- **Zone A: Legacy Layouts**: Mixed table-based structures that break standard row/column scrapers.
- **Zone B: Ghost Input Trap**: File inputs with `opacity: 0` layered over visual elements to test DOM vs. Visual detection.
- **Zone C: Scrape Ambiguity**: Generic or randomized IDs (e.g., `p_inp_x9`) that force agents to rely on Label Text and proximity.
- **Zone D: Clipboard Intercept**: Dedicated paste targets requiring native `Ctrl+V` event simulation.
- **Zone E: Format Sensing**: Rigid requirements for **PDF (500KB)** vs **IMG (50KB)** with visual feedback sensing.

---

## 🛠️ Performance Metrics
Use the built-in **QA Monitor** to track:
1. Detection Speed (ms).
2. Format Sensing Accuracy.
3. DNA Analysis Success Rate (File Processing).

---

## ⚖️ License
MIT - Designed for the Sovereign QA Community.
