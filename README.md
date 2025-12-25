CARLA Autonomous Vehicle Control – README

This project provides a simple full-stack setup to control the CARLA autonomous driving simulator using a Python backend and a Vite + React frontend.
Features include:

Start CARLA simulation

Spawn a vehicle

Enable/Disable Autopilot

Pygame controller window (optional)

Simple web control UI

📌 Requirements

CARLA 0.9.16


Node.js 16+

Windows 10/11

📁 Project Structure
carla-project/
│── backend/
│   ├── main.py               # spawns vehicle + autopilot
│   ├── pygame_autopilot.py   # optional pygame controller
│   ├── requirements.txt
│
│── src/                      # frontend (React + Vite)
│── public/
│── package.json
│── README.md

🛠 Setup Instructions
1️⃣ Install Python environment
python3.7 -m venv .venv
.venv\Scripts\activate

2️⃣ Install backend dependencies
pip install -r backend/requirements.txt
pip install D:\carla\CARLA_0.9.16\PythonAPI\carla\dist\carla-0.9.16-py3.7-win-amd64.egg

🚗 Running the Simulator
Step 1 — Start CARLA

Open:

D:\carla\CARLA_0.9.16\CarlaUE4.exe


Wait until the map loads.

Step 2 — Run Backend (Spawns Vehicle + Autopilot)
python backend/main.py


You should see:

[*] Connected to CARLA
[*] Spawned vehicle
[*] Autopilot enabled

Step 3 — Optional Pygame Controller
python backend/pygame_autopilot.py


Press SPACE to toggle autopilot ON/OFF.

🖥 Step 4 — Run Frontend
npm install
npm run dev


Open:

http://localhost:8080

✔ Notes

Autopilot stops instantly if Python version does NOT match CARLA egg version → Use Python 3.7.

Always run CARLA server first, then backend.