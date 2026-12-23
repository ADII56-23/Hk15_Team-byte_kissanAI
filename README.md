# AI Farm Operations Copilot 🌱

**An AI-powered decision-support platform for smarter farm operations.**

AI Farm Operations Copilot turns farm-related data into practical operational plans. It combines irrigation-urgency prediction, task prioritization, and explainable AI insights to help users understand what needs attention and why.

> **Project focus:** Applying machine learning and LLM-driven insights to support day-to-day farm decisions.

---

## At a glance

| Area | What it does |
|---|---|
| Irrigation urgency | Uses ML-simulated logic to estimate when crops need water. |
| Task prioritization | Ranks operational tasks using irrigation needs, weather, and labor considerations. |
| Explainable recommendations | Presents action plans with reasoning behind each recommendation. |
| Operations dashboard | Brings weather information, forecast charts, and a chat interface into a responsive UI. |

## Key capabilities

### 💧 Irrigation urgency prediction
Estimates when crops may need watering, helping users identify irrigation tasks that require attention.

### 📋 Task prioritization
Uses irrigation requirements, weather, and labor considerations to rank farm tasks and support better planning.

### 🧠 Explainable AI insights
Provides structured action plans and explains the reasoning behind recommendations, making the output easier to understand and act on.

### 📊 Interactive dashboard
Provides a responsive interface with weather integration, forecast charts, and a chat interface for interacting with the system.

---

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite |
| Styling | Tailwind CSS v4 |
| UI and icons | Lucide |
| Animations | Framer Motion |
| Data visualization | Recharts |
| Backend | FastAPI, Python |
| Machine learning and numerical processing | Scikit-learn, NumPy |
| ASGI server | Uvicorn |

## Project structure

```text
.
├── client/       # React frontend
└── server/       # FastAPI backend, ML prediction layer, and decision engine
```

## Getting started

### Prerequisites

Make sure you have the following installed:

- Python
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone https://github.com/ADII56-23/Hk15_Team-byte_kissanAI.git
cd Hk15_Team-byte_kissanAI
```

### 2. Start the backend

```bash
cd server
python -m pip install -r requirements.txt
python main.py
```

### 3. Start the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Use the local URL printed by Vite to open the frontend in your browser.

---

## How it works

At a high level, the platform brings together three parts:

1. **Farm decision inputs** — information relevant to irrigation, weather, and available labor.
2. **Prediction and decision logic** — the backend's ML prediction layer and task-prioritization engine.
3. **Actionable output** — structured recommendations and explanations presented through the dashboard.

```text
Farm-related inputs
        |
        v
Backend: prediction layer
        |
        v
Task prioritization and decision engine
        |
        v
Explainable action plans
        |
        v
Dashboard and chat interface
```

## Why this project

Farm operations involve decisions about what work should be done and what needs attention first. This project explores how machine learning and LLM-driven insights can turn relevant farm data into prioritized, understandable operational guidance.

## Project links

- **Repository:** https://github.com/ADII56-23/Hk15_Team-byte_kissanAI
- **Live demo:** Add your deployment URL here, if available.
- **Demo video:** Add your demo video link here, if available.

## Screenshots

Add application screenshots here to help visitors quickly understand the user interface and key workflows.

```md
<!-- Example:
![Dashboard](docs/images/dashboard.png)
![Task recommendations](docs/images/task-recommendations.png)
-->
```

## Contributors

Add the project contributors and their roles here.

---

*Built to explore practical applications of AI and machine learning in farm operations.*
