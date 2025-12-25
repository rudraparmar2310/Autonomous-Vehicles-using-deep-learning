# 🚗 CARLA Autonomous Vehicle Control System

A modern web-based control panel for managing CARLA autonomous vehicle simulations with one-click commands.

## ✨ Features

- **One-Click Commands**: Start/stop CARLA and autopilot with single button clicks
- **Real-Time Monitoring**: Live status updates via WebSocket connection
- **Process Management**: Track PIDs and manage processes gracefully
- **Emergency Stop**: Kill all processes instantly if needed
- **Modern UI**: Dark-themed interface with responsive design
- **Professional Backend**: FastAPI server with robust error handling

## 🎯 Quick Start

### Prerequisites

- Python 
- Node.js 16+
- CARLA 0.9.16 (or your version)
- Your trained autopilot model

### 1️⃣ Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install Python dependencies
pip install -r requirements-backend.txt

# Configure CARLA path
# Edit main.py line 18: CARLA_PATH = r"YOUR_CARLA_PATH"
# Edit main.py line 19: CARLA_EXECUTABLE = "CarlaUE4.exe" (or CarlaUE4.sh for Linux)

# Run the backend
python main.py
```

Backend will start on: `http://localhost:8000`

### 2️⃣ Frontend Setup

```bash
# Install dependencies (from project root)
npm install

# Run development server
npm run dev
```

Frontend will start on: `http://localhost:8080`

## 📋 Configuration Steps

### Configure CARLA Path

1. Open `backend/main.py`
2. Update line 18:
   ```python
   CARLA_PATH = r"D:\carla\CARLA_0.9.16"  # Your CARLA installation path
   ```
3. Update line 19 (if Linux):
   ```python
   CARLA_EXECUTABLE = "CarlaUE4.sh"  # Linux executable
   ```

### Configure Autopilot Script

1. Open `backend/main.py`
2. Go to line 161 in the `run_autopilot()` function
3. Update the autopilot script path:
   ```python
   autopilot_script = os.path.join(os.path.dirname(__file__), "YOUR_SCRIPT.py")
   ```

You can use:
- `python_project_demo.py` - Demo script for testing
- Your own custom autopilot script

## 🎮 How to Use

1. **Start Backend**: Run `python backend/main.py`
2. **Open Frontend**: Navigate to `http://localhost:8080`
3. **Start CARLA**: Click "Start CARLA Simulation" button
4. **Wait**: CARLA takes 10-15 seconds to fully initialize
5. **Run Autopilot**: Once CARLA is running, click "Run Autopilot"
6. **Monitor**: Watch real-time status updates
7. **Stop**: Use individual stop buttons or emergency stop

## 🔌 API Endpoints

Your backend provides these endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| GET | `/status` | Get process status |
| POST | `/start-carla` | Start CARLA simulation |
| POST | `/stop-carla` | Stop CARLA |
| POST | `/run-autopilot` | Start autopilot |
| POST | `/stop-autopilot` | Stop autopilot |
| POST | `/emergency-stop` | Kill all processes |
| WS | `/ws` | WebSocket real-time updates |

### API Documentation

Once backend is running:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 📁 Project Structure

```
project/
├── backend/
│   ├── main.py                          # FastAPI server
│   ├── requirements-backend.txt         # Backend dependencies
│   ├── generate_steering_from_masks.py  # Steering generation
│   ├── python_project_demo.py          # Demo autopilot
│   └── README.md
├── src/
│   ├── components/
│   │   ├── StatusCard.tsx              # Status display
│   │   ├── ControlSection.tsx          # Control section
│   │   └── ThemeProvider.tsx           # Dark theme
│   ├── hooks/
│   │   └── useCarlaControl.ts          # CARLA control logic
│   └── pages/
│       └── Index.tsx                    # Main interface
└── PROJECT_SETUP.md                     # This file
```

## 🛠️ Integration with Your Models

### Using Your Own Autopilot

1. Copy your autopilot script to `backend/` folder
2. Update `backend/main.py` line 161:
   ```python
   autopilot_script = os.path.join(os.path.dirname(__file__), "your_script.py")
   ```

### Using Your Trained Models

The provided `python_project_demo.py` shows how to:
- Load trained PilotNet models
- Process steering predictions
- Visualize results

You can integrate your own:
- Lane detection models
- Steering prediction networks
- End-to-end driving models

## 🔍 Troubleshooting

### Backend Won't Start
- ✅ Check Python version: `python --version` (need 3.8+)
- ✅ Install dependencies: `pip install -r requirements-backend.txt`
- ✅ Check port 8000 is available

### CARLA Won't Start
- ✅ Verify CARLA path in `backend/main.py`
- ✅ Check CARLA executable exists
- ✅ Ensure sufficient disk space and RAM
- ✅ Check CARLA logs in terminal

### Frontend Can't Connect
- ✅ Confirm backend is running on port 8000
- ✅ Check browser console for errors
- ✅ Verify no firewall blocking connections
- ✅ Check CORS settings in `backend/main.py`

### Autopilot Won't Start
- ✅ Make sure CARLA is running first
- ✅ Check autopilot script path is correct
- ✅ Verify Python dependencies are installed
- ✅ Check backend terminal for error messages

## 🚀 Production Deployment

### Backend

Use a production server:

```bash
# Option 1: Gunicorn
pip install gunicorn
gunicorn backend.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000

# Option 2: Uvicorn
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Frontend

```bash
# Build for production
npm run build

# Serve dist/ folder with nginx, Apache, or any static server
```

### Update API URL

For production, update `src/hooks/useCarlaControl.ts`:

```typescript
const API_URL = "http://your-production-server:8000";
```

## 💡 Key Features Explained

### Real-Time Status Updates
- WebSocket connection for instant updates
- Fallback polling every 2 seconds
- Auto-reconnect on connection loss

### Process Management
- Tracks process IDs (PIDs)
- Graceful shutdown with process tree cleanup
- Prevents duplicate processes

### Error Handling
- User-friendly error messages
- Backend validation
- Toast notifications for all actions

### Safety Features
- Emergency stop kills all processes
- State validation before actions
- Connection status indicator

## 📊 Monitoring

The interface shows:
- ✅ CARLA simulator status + PID
- ✅ Autopilot status + PID
- ✅ Overall system status
- ✅ Connection indicator
- ✅ Real-time updates

## 🔐 Security Notes

For production deployment:
- Add authentication
- Use HTTPS/WSS
- Implement rate limiting
- Restrict CORS origins
- Use environment variables for sensitive data

## 📝 Next Steps

1. **Test the System**: Run through the quick start guide
2. **Configure Paths**: Update CARLA and script paths
3. **Test CARLA Start**: Verify CARLA launches correctly
4. **Test Autopilot**: Run your autopilot script
5. **Customize**: Modify UI or add new features

## 🤝 Support

Need help? Check:
- Backend logs in terminal where `python main.py` is running
- Browser console (F12) for frontend errors
- API documentation at `http://localhost:8000/docs`
- Review `DEPLOYMENT.md` for detailed setup

## 📜 License

This project integrates:
- Your CARLA autonomous vehicle code
- FastAPI backend
- React frontend
- Tailwind CSS styling

---

**Ready to drive autonomously?** Follow the Quick Start guide above! 🚗💨
