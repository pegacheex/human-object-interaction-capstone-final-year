# HOI - Human-Object Interaction Tracker

A complete system for tracking and analyzing human-object interactions using computer vision, built with a **FastAPI backend**, **React (Vite + Tailwind) frontend**, and **MySQL** persistence. The legacy Streamlit dashboard is still available but optional.

## 🎯 Features

- ✅ Real-time video capture from webcam
- ✅ YOLO object detection and tracking
- ✅ MediaPipe pose estimation
- ✅ Human-object interaction classification
- ✅ RESTful API endpoints (testable with Postman)
- ✅ WebSocket support for real-time updates
- ✅ MJPEG video streaming
- ✅ React dashboard (modern UI)
- ✅ Optional Streamlit monitoring dashboard
- ✅ MySQL storage for interaction events

## 📁 Project Structure

```
hoi/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI application
│   │   ├── config/
│   │   │   └── database.py      # SQLAlchemy + MySQL config
│   │   ├── routes/
│   │   │   ├── video_routes.py  # Video stream endpoints
│   │   │   └── detection_routes.py  # Detection & events endpoints
│   │   ├── services/
│   │   │   ├── video_stream.py  # Video capture service
│   │   │   ├── yolo_detection.py  # YOLO detection service
│   │   │   ├── pose_estimation.py  # Pose estimation service
│   │   │   └── interaction_logic.py  # Interaction classification
│   │   └── models/
│   │       ├── schemas.py       # Pydantic models (API)
│   │       └── db_models.py     # SQLAlchemy models (DB)
│   ├── requirements.txt
│   └── README.md
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx              # React dashboard
│   │   ├── components/          # Video, overlay, controls, panels
│   │   └── utils/               # REST + WebSocket clients
│   ├── package.json
│   └── vite.config.ts
│
├── streamlit_app/               # Legacy dashboard (optional)
│   ├── app.py
│   └── ...
│
├── docker-compose.yml           # Backend + frontend + MySQL stack
└── README.md
```

## 🚀 Quick Start (Local, without Docker)

### 1. Backend + MySQL

1. **Start MySQL** (locally or using Docker):
   - Database: `hoi_db`
   - User: `hoi_user`
   - Password: `hoi_password`
2. Set ENV or rely on defaults:
   - `DATABASE_URL=mysql+pymysql://hoi_user:hoi_password@localhost:3306/hoi_db`
3. Install and run backend:

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend will be available at:
- API: http://localhost:8000
- API Docs: http://localhost:8000/docs

### 2. React Frontend

```bash
cd frontend
npm install
# Optional: point to a different backend
# echo "VITE_API_BASE=http://localhost:8000/api/v1" > .env.local
npm run dev
```

React dashboard will be available at:
- UI: http://localhost:5173

The frontend calls:
- `VITE_API_BASE` (default `http://localhost:8000/api/v1`) for REST
- `VITE_WS_BASE` (default `ws://localhost:8000/api/v1/ws/stream`) for WebSocket
- `VITE_VIDEO_BASE` (default `http://localhost:8000/api/v1/video.mjpg`) for MJPEG

### 3. Optional: Streamlit App

```bash
cd streamlit_app
pip install -r requirements.txt
streamlit run app.py
```

Streamlit app will be available at:
- Dashboard: http://localhost:8501

## 📡 API Endpoints

### Video Control
- `POST /api/v1/start` - Start video stream
- `POST /api/v1/stop` - Stop video stream
- `GET /api/v1/status` - Get system status
- `GET /api/v1/video.mjpg` - MJPEG video stream
- `WS /api/v1/ws/stream` - WebSocket real-time data

### Detection & Interactions
- `GET /api/v1/detections` - Get latest detections
- `GET /api/v1/interactions` - Get latest interactions
- `GET /api/v1/summary` - Get detection summary

## 🧪 Testing with Postman

### Start Stream
```http
POST http://localhost:8000/api/v1/start
Content-Type: application/json

{
  "source": null,
  "conf_threshold": 0.6,
  "yolo_weights": "yolov8n.pt"
}
```

### Get Status
```http
GET http://localhost:8000/api/v1/status
```

### Get Detections
```http
GET http://localhost:8000/api/v1/detections
```

### Get Interactions
```http
GET http://localhost:8000/api/v1/interactions
```

### Stop Stream
```http
POST http://localhost:8000/api/v1/stop
```

## 🎮 Usage Flow

1. **Start Backend + MySQL**: run FastAPI server (or `docker-compose up`)
2. **Start Stream**: use React UI or Postman to call `POST /api/v1/start`
3. **Monitor**: use React dashboard for live video, overlays, and stats
4. **Persist Events**: enable recording (via API) and events are saved to MySQL
5. **Stop Stream**: stop when finished

## 🔧 Configuration

### Video Source
- `null` or `0`: Webcam (default)
- File path: `"/path/to/video.mp4"`
- RTSP/HTTP: `"rtsp://..."` or `"http://..."`

### Confidence Threshold
- Range: 0.1 - 1.0
- Default: 0.6
- Lower = more detections (may include false positives)
- Higher = fewer detections (more accurate)

### YOLO Model
- Default: `yolov8n.pt` (nano - fastest)
- Options: `yolov8s.pt`, `yolov8m.pt`, `yolov8l.pt`, `yolov8x.pt`

## 📊 Interaction Types

The system classifies interactions based on hand proximity to objects:

- **holding**: Hand very close to object (< 40px)
- **touching**: Hand near object (< 80px)
- **approaching**: Hand moving toward object
- **no_interaction**: No significant interaction

## 🛠️ Technologies

- **Backend**: FastAPI, Uvicorn
- **Computer Vision**: YOLO (Ultralytics), MediaPipe, OpenCV
- **Tracking**: DeepSORT
- **Frontend**: Streamlit
- **API Testing**: Postman compatible

## 📝 Requirements

### Backend
- Python 3.8+
- FastAPI
- OpenCV
- Ultralytics YOLO
- MediaPipe
- DeepSORT
- SQLAlchemy + PyMySQL (MySQL)

### Frontend
- React 18 (Vite)
- Tailwind CSS
- (Optional) Streamlit stack still works as before

## 🔍 Troubleshooting

### Backend Not Starting
```bash
# Check if port 8000 is available
netstat -ano | findstr :8000

# Test backend health
curl http://localhost:8000/health
```

### Video Stream Not Working
1. **Backend must be running first** - Start backend before frontend
2. **Check browser console** - Press F12 and look for errors
3. **Camera access** - Close other apps using camera (Zoom, Teams, Skype)
4. **Windows Privacy** - Settings → Privacy → Camera → Allow desktop apps
5. **Wait for initialization** - Give it 2-3 seconds after clicking Start

### Camera Not Found
- The backend automatically scans cameras 0-5 with multiple backends
- For Iriun webcam: Install from https://iriun.com/ and connect phone
- Check backend console for camera detection logs
- Ensure no other application is using the camera

### Low FPS / Performance Issues
- Use YOLOv8n model (fastest)
- Close unnecessary applications
- Reduce camera resolution in settings
- Check CPU usage

### Frontend Connection Errors
- Verify backend is running: `curl http://localhost:8000/health`
- Check CORS settings in `backend/app/main.py`
- Ensure ports 8000 (backend) and 5173 (frontend) are not blocked

## 📚 Documentation

- [Quick Start Guide](START_HERE.md) - Step-by-step setup instructions
- [Backend README](backend/README.md) - Backend API details
- [Streamlit App README](streamlit_app/README.md) - Legacy dashboard
- [API Documentation](http://localhost:8000/docs) - Interactive API docs (when backend is running)

## 🤝 Contributing

This is a modular project structure. Each component can be extended:

- Add new detection models in `services/yolo_detection.py`
- Enhance interaction logic in `services/interaction_logic.py`
- Add new API endpoints in `routes/`
- Extend Streamlit dashboard in `streamlit_app/app.py`

## 📄 License

This project is for educational and research purposes.

## 🙏 Acknowledgments

- Ultralytics for YOLO
- Google MediaPipe for pose estimation
- DeepSORT for object tracking

