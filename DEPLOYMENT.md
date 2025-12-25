# CARLA Autopilot Control - Deployment Guide

## 🚀 Quick Start

### Backend Setup

1. **Navigate to backend directory:**
```bash
cd backend
```

2. **Install Python dependencies:**
```bash
pip install -r requirements-backend.txt
```

3. **Configure CARLA path:**
   - Open `backend/main.py`
   - Update line 18: `CARLA_PATH = r"D:\carla\CARLA_0.9.16"` to your CARLA installation path
   - Update line 19: `CARLA_EXECUTABLE = "CarlaUE4.exe"` (use `"CarlaUE4.sh"` for Linux)

4. **Run the backend server:**
```bash
python main.py
```

Backend will start on `http://localhost:8000`

### Frontend Setup

1. **Install dependencies:**
```bash
npm install
```

2. **Run development server:**
```bash
npm run dev
```

Frontend will start on `http://localhost:8080`

## 📁 Project Structure

```
project/
├── backend/
│   ├── main.py                          # FastAPI backend server
│   ├── requirements-backend.txt         # Python dependencies
│   ├── generate_steering_from_masks.py  # Steering generation script
│   ├── python_project_demo.py          # Demo autopilot script
│   └── README.md                        # Backend documentation
├── src/
│   ├── components/
│   │   ├── StatusCard.tsx              # Status display component
│   │   └── ControlSection.tsx          # Control section component
│   ├── hooks/
│   │   └── useCarlaControl.ts          # CARLA control hook
│   └── pages/
│       └── Index.tsx                    # Main page
└── DEPLOYMENT.md                        # This file
```

## 🔧 Configuration

### Backend Configuration

Edit `backend/main.py`:

```python
# Line 18-19: Update CARLA paths
CARLA_PATH = r"YOUR_CARLA_INSTALLATION_PATH"
CARLA_EXECUTABLE = "CarlaUE4.exe"  # or "CarlaUE4.sh" for Linux
```

### Autopilot Script Configuration

In `backend/main.py`, line 161, update the autopilot script path:

```python
autopilot_script = os.path.join(os.path.dirname(__file__), "YOUR_AUTOPILOT_SCRIPT.py")
```

## 🌐 API Endpoints

- `GET /` - Health check
- `GET /status` - Get process status
- `POST /start-carla` - Start CARLA simulation
- `POST /stop-carla` - Stop CARLA simulation  
- `POST /run-autopilot` - Run autopilot script
- `POST /stop-autopilot` - Stop autopilot
- `POST /emergency-stop` - Kill all processes
- `WS /ws` - WebSocket for real-time updates

## 🎯 Usage

1. **Start the backend server** (see Backend Setup above)
2. **Open the web interface** at `http://localhost:8080`
3. **Click "Start CARLA Simulation"** - Launches CARLA
4. **Click "Run Autopilot"** - Starts your autopilot script
5. **Monitor status** in real-time via WebSocket connection
6. **Use "Emergency Stop"** if you need to kill all processes

## 🔍 Troubleshooting

### Backend won't start
- Check if Python 3.8+ is installed
- Verify all dependencies are installed: `pip install -r requirements-backend.txt`
- Check if port 8000 is available

### CARLA won't start
- Verify CARLA path in `backend/main.py` is correct
- Check if CARLA executable exists at the specified path
- Ensure you have permissions to execute CARLA

### Frontend can't connect
- Make sure backend is running on port 8000
- Check browser console for CORS errors
- Verify API_URL in `src/hooks/useCarlaControl.ts` is correct

### WebSocket disconnects
- Check if firewall is blocking WebSocket connections
- Verify backend server is still running
- The app will auto-reconnect every 3 seconds

## 📊 Monitoring

The application provides:
- **Real-time status updates** via WebSocket
- **Process ID tracking** for CARLA and autopilot
- **Connection status indicator**
- **Toast notifications** for all actions
- **Automatic status polling** every 2 seconds as backup

## 🛡️ Safety Features

- **Process validation** before starting/stopping
- **Graceful shutdown** with process tree cleanup
- **Emergency stop** to kill all processes
- **State validation** to prevent duplicate processes
- **Error handling** with user-friendly messages

## 🚀 Production Deployment

### Backend

1. Use a production WSGI server:
```bash
pip install gunicorn
gunicorn backend.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

2. Or use uvicorn directly:
```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Frontend

1. Build for production:
```bash
npm run build
```

2. Serve the `dist` folder using nginx, Apache, or any static file server

### Environment Variables

For production, update API URL in frontend:
- Edit `src/hooks/useCarlaControl.ts`
- Change `API_URL` to your production backend URL

## 📝 Notes

- The backend must be running before starting the frontend
- CARLA takes ~10-15 seconds to fully start
- Autopilot requires CARLA to be running first
- All processes are tracked by PID for reliable management
- WebSocket provides real-time updates every 2 seconds

## 🤝 Support

For issues:
1. Check the console logs in browser
2. Check backend terminal output
3. Verify CARLA path configuration
4. Review API documentation at `http://localhost:8000/docs`
