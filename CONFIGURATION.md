# ⚙️ Configuration Guide

This guide will help you configure the CARLA Autonomous Vehicle Control System with your specific setup.

## 🎯 Required Configurations

### 1. CARLA Installation Path

**File**: `backend/main.py`  
**Lines**: 18-19

```python
# Windows Configuration
CARLA_PATH = r"D:\carla\CARLA_0.9.16"
CARLA_EXECUTABLE = "CarlaUE4.exe"

# Linux Configuration  
CARLA_PATH = "/home/user/CARLA_0.9.16"
CARLA_EXECUTABLE = "CarlaUE4.sh"

# macOS Configuration
CARLA_PATH = "/Users/user/CARLA_0.9.16"
CARLA_EXECUTABLE = "CarlaUE4.sh"
```

**Your Current Configuration**:
- Path: `D:\carla\CARLA_0.9.16`
- OS: Windows
- Executable: `CarlaUE4.exe`

**How to Update**:
1. Open `backend/main.py`
2. Find line 18: `CARLA_PATH = r"D:\carla\CARLA_0.9.16"`
3. Replace with your actual CARLA installation path
4. Ensure the path exists and contains the CARLA executable

---

### 2. Autopilot Script Path

**File**: `backend/main.py`  
**Function**: `run_autopilot()`  
**Line**: ~161

```python
# Current configuration (demo script)
autopilot_script = os.path.join(os.path.dirname(__file__), "python_project_demo.py")

# Example: Use your custom script
autopilot_script = os.path.join(os.path.dirname(__file__), "my_autopilot.py")

# Example: Absolute path
autopilot_script = r"C:\Users\username\my_carla_project\autopilot.py"
```

**Available Scripts**:
- `python_project_demo.py` - Demo script (currently configured)
- `generate_steering_from_masks.py` - Steering generation script
- Your custom autopilot script

**How to Update**:
1. Copy your autopilot script to `backend/` folder
2. Open `backend/main.py`
3. Find the `run_autopilot()` function (around line 161)
4. Update `autopilot_script` variable with your script name

---

### 3. Frontend API URL

**File**: `src/hooks/useCarlaControl.ts`  
**Line**: 14

```typescript
// Development (default - no change needed)
const API_URL = "http://localhost:8000";

// Production - replace with your server
const API_URL = "http://your-production-server.com:8000";

// Same machine, different port
const API_URL = "http://localhost:9000";
```

**When to Update**:
- ✅ **Development**: Keep as `http://localhost:8000`
- ✅ **Production**: Change to your server's URL
- ✅ **Different port**: Update port number if backend runs on different port

---

## 🔍 Path Verification Checklist

### Before Starting Backend

- [ ] CARLA installation path exists
- [ ] CARLA executable file exists at the path
- [ ] You can run CARLA manually from terminal
- [ ] Python 3.8+ is installed
- [ ] All Python dependencies installed

### Verify CARLA Path

**Windows**:
```cmd
dir "D:\carla\CARLA_0.9.16\CarlaUE4.exe"
```

**Linux/Mac**:
```bash
ls -la /path/to/CARLA_0.9.16/CarlaUE4.sh
```

If file exists ✅, your path is correct!

### Verify Python Dependencies

```bash
cd backend
pip install -r requirements-backend.txt
python -c "import fastapi; print('FastAPI installed!')"
```

---

## 📂 Your File Structure

After configuration, your structure should look like:

```
project/
├── backend/
│   ├── main.py                          ← Configure CARLA path here
│   ├── requirements-backend.txt
│   ├── python_project_demo.py          ← Default autopilot script
│   ├── your_autopilot.py               ← Your custom script (optional)
│   └── ...
├── src/
│   └── hooks/
│       └── useCarlaControl.ts          ← Configure API URL (if needed)
└── ...
```

---

## 🚦 Testing Your Configuration

### Step 1: Test Backend Startup

```bash
cd backend
python main.py
```

**Expected Output**:
```
INFO:     Started server process [12345]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

✅ Backend is working!

### Step 2: Test Backend Health

Open browser: `http://localhost:8000`

**Expected Response**:
```json
{"message": "CARLA Autopilot Control API is running"}
```

✅ API is responding!

### Step 3: Test CARLA Path

Open browser: `http://localhost:8000/docs`

Try the `/start-carla` endpoint with the "Try it out" button.

**If successful**: ✅ CARLA path is correct!  
**If error**: ❌ Check CARLA path configuration

---

## 🛠️ Configuration Examples

### Example 1: Standard Windows Setup

```python
# backend/main.py
CARLA_PATH = r"C:\CARLA_0.9.16"
CARLA_EXECUTABLE = "CarlaUE4.exe"
```

```python
# In run_autopilot() function
autopilot_script = os.path.join(os.path.dirname(__file__), "python_project_demo.py")
```

### Example 2: Linux Research Server

```python
# backend/main.py
CARLA_PATH = "/opt/carla/CARLA_0.9.16"
CARLA_EXECUTABLE = "CarlaUE4.sh"
```

```python
# In run_autopilot() function
autopilot_script = "/home/researcher/carla_projects/my_autopilot.py"
```

### Example 3: Multiple Autopilot Scripts

```python
# backend/main.py - Add configuration at top
AUTOPILOT_SCRIPTS = {
    "demo": "python_project_demo.py",
    "production": "my_trained_model.py",
    "experimental": "new_algorithm.py"
}

# In run_autopilot() function - use specific script
current_script = "production"  # Change this to switch scripts
autopilot_script = os.path.join(
    os.path.dirname(__file__), 
    AUTOPILOT_SCRIPTS[current_script]
)
```

---

## 🔧 Advanced Configuration

### Change Backend Port

**File**: `backend/main.py`  
**Last line** (~end of file):

```python
if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)  # Change 8000 to your port
```

**Remember to update frontend** `src/hooks/useCarlaControl.ts`:
```typescript
const API_URL = "http://localhost:YOUR_NEW_PORT";
```

### Enable Debug Logging

**File**: `backend/main.py`  
Add at the top:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### CORS Configuration

**File**: `backend/main.py`  
Find CORS middleware (~line 25):

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:8080"],  # Restrict to specific origin
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

---

## ⚠️ Common Configuration Issues

### Issue: "CARLA executable not found"

**Solution**:
1. Check CARLA_PATH is correct
2. Verify file exists: `CarlaUE4.exe` (Windows) or `CarlaUE4.sh` (Linux)
3. Use raw string: `r"C:\path"` (note the `r`)

### Issue: "Permission denied"

**Windows**: Run terminal as Administrator  
**Linux/Mac**: 
```bash
chmod +x /path/to/CARLA_0.9.16/CarlaUE4.sh
```

### Issue: "Module not found"

**Solution**:
```bash
cd backend
pip install -r requirements-backend.txt
pip install carla==0.9.16  # Match your CARLA version
```

### Issue: "Port already in use"

**Solution**:
```bash
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :8000
kill -9 <PID>
```

---

## ✅ Configuration Complete!

Once you've completed these configurations:

1. ✅ CARLA path is set correctly
2. ✅ Autopilot script path is configured
3. ✅ Backend dependencies installed
4. ✅ Frontend dependencies installed
5. ✅ Paths verified

**You're ready to run!** 🚀

Next steps:
1. Start backend: `python backend/main.py`
2. Start frontend: `npm run dev`
3. Open `http://localhost:8080`
4. Click "Start CARLA Simulation"

---

## 📞 Need Help?

If configuration issues persist:
1. Check backend terminal output for errors
2. Check browser console (F12) for frontend errors
3. Verify all paths with `ls` or `dir` commands
4. Review `PROJECT_SETUP.md` for detailed setup guide
5. Check `DEPLOYMENT.md` for troubleshooting section
