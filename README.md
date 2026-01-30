# Patient Activity & Posture Monitoring System

A comprehensive real-time patient monitoring system that uses computer vision and AI to detect falls, unsafe postures, prolonged immobility, and abnormal movements.

## Features

### 🎥 Live Video Monitoring
- Real-time camera feed with pose detection overlay
- MediaPipe-based body landmark tracking (33 points)
- Live activity classification
- Recording capability with local storage

### 🚨 Intelligent Alert System
- **Fall Detection**: Sudden acceleration + horizontal orientation detection
- **Immobility Tracking**: Configurable timeout alerts
- **Posture Analysis**: Body angle deviation monitoring
- **Abnormal Movement**: Erratic pattern detection
- Multi-channel notifications (Email, Browser, SMS)
- Alert prioritization and escalation
- Real-time voice announcements for critical events

### 📊 Analytics Dashboard
- Real-time activity metrics
- Historical trend analysis
- Alert statistics by type and severity
- Activity breakdown charts
- Interactive data visualizations with Chart.js

### 📹 Video Upload & Analysis
- Upload pre-recorded videos for analysis
- **Video Preview**: Preview uploaded footage before processing
- Drag-and-drop upload interface
- Automatic processing and alert detection
- Detailed results with timestamps
- Support for MP4, AVI, MOV, MKV formats (Max 100MB)

### 🎨 Modern UI Design
- **Liquid Glass Effect**: Premium glassmorphism aesthetic throughout
- Frosted glass components with backdrop blur
- Animated gradient backgrounds
- Smooth hover effects and transitions
- Responsive design for all screen sizes
- Dark theme optimized for extended viewing

## Technology Stack

### Backend
- **Python 3.8+**
- **Flask** - Web framework
- **Flask-SocketIO** - Real-time communication
- **OpenCV** - Video processing
- **MediaPipe** - Pose detection
- **SQLAlchemy** - Database ORM
- **SQLite** - Database

### Frontend
- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Socket.IO Client** - Real-time updates
- **Chart.js** - Data visualization
- **Axios** - HTTP client
- **Lucide React** - Icon library
- **Modern CSS** - Glassmorphism effects with backdrop-filter

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Node.js 16 or higher
- Webcam (for live monitoring)

### Quick Start

1. **Clone or navigate to the project directory**
   ```bash
   cd "d:\PROJECT\srusti hack\health 02"
   ```

2. **Run the application**
   ```bash
   run.bat
   ```

   This will:
   - Create Python virtual environment
   - Install all backend dependencies
   - Install all frontend dependencies
   - Start backend server on http://localhost:5000
   - Start frontend server on http://localhost:5173

3. **Access the application**
   - Open your browser and go to: http://localhost:5173

### Manual Setup

#### Backend Setup
```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

#### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

## Configuration

Edit `backend/config.py` to customize:

### Detection Thresholds
- `FALL_DETECTION_THRESHOLD`: Confidence threshold for fall detection (default: 0.7)
- `IMMOBILITY_TIMEOUT`: Seconds before immobility alert (default: 3600)
- `UNSAFE_POSTURE_ANGLE`: Degrees deviation for unsafe posture (default: 45)
- `MOVEMENT_THRESHOLD`: Minimum movement to be considered active (default: 0.02)

### Alert Settings
- `ALERT_COOLDOWN`: Seconds between similar alerts (default: 60)
- `EMAIL_ALERTS_ENABLED`: Enable/disable email notifications
- `SMS_ALERTS_ENABLED`: Enable/disable SMS notifications

### Email Configuration (Optional)
```python
SMTP_SERVER = 'smtp.gmail.com'
SMTP_PORT = 587
SMTP_USERNAME = 'your-email@gmail.com'
SMTP_PASSWORD = 'your-app-password'
ALERT_EMAIL_RECIPIENTS = ['recipient@example.com']
```

### SMS Configuration (Optional - Twilio)
```python
TWILIO_ACCOUNT_SID = 'your-account-sid'
TWILIO_AUTH_TOKEN = 'your-auth-token'
TWILIO_PHONE_NUMBER = '+1234567890'
ALERT_PHONE_NUMBERS = ['+0987654321']
```

## Usage Guide

### Live Monitoring
1. Click "Start Camera" in the sidebar
2. Grant camera permissions when prompted
3. View live feed with pose detection overlay
4. Monitor real-time activity status
5. Receive instant alerts for detected risks

### Recording
1. Start the camera
2. Click "Start Recording"
3. Record patient activity
4. Click "Stop Recording" to save
5. Videos are saved in the `videos/` directory

### Video Upload
1. Navigate to "Upload Video" tab
2. Drag and drop a video file or click to select
3. Supported formats: MP4, AVI, MOV, MKV (Max 100MB)
4. Wait for processing to complete
5. View detected alerts and statistics

### Alert Management
1. Navigate to "Alerts" tab
2. Filter alerts by type or severity
3. Click checkmark to acknowledge alerts
4. View alert history and timestamps

### Statistics
1. Navigate to "Statistics" tab
2. View key metrics and charts
3. Analyze activity patterns
4. Monitor trends over time

## Project Structure

```
health 02/
├── backend/
│   ├── app.py                 # Main Flask application
│   ├── config.py              # Configuration settings
│   ├── models.py              # Database models
│   ├── pose_detector.py       # MediaPipe pose detection
│   ├── activity_monitor.py    # Activity classification
│   ├── video_processor.py     # Video handling
│   ├── alert_manager.py       # Alert system
│   ├── speech_announcer.py    # Voice announcement system
│   ├── utils.py               # Utility functions
│   └── requirements.txt       # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard.jsx          # Main dashboard
│   │   │   ├── Dashboard.css          # Dashboard styles
│   │   │   ├── LiveVideoStream.jsx    # Live camera feed
│   │   │   ├── LiveVideoStream.css    # Stream styles
│   │   │   ├── AlertPanel.jsx         # Alert management
│   │   │   ├── AlertPanel.css         # Alert styles
│   │   │   ├── Statistics.jsx         # Analytics view
│   │   │   ├── Statistics.css         # Statistics styles
│   │   │   ├── VideoUpload.jsx        # Video upload
│   │   │   ├── VideoUpload.css        # Upload styles
│   │   │   ├── HealthMetrics.jsx      # Health metrics
│   │   │   ├── HealthMetrics.css      # Metrics styles
│   │   │   ├── ActivityTimeline.jsx   # Activity timeline
│   │   │   └── ActivityTimeline.css   # Timeline styles
│   │   ├── App.jsx            # Root component
│   │   ├── App.css            # App styles
│   │   ├── main.jsx           # Entry point
│   │   └── index.css          # Global styles + glassmorphism
│   ├── package.json
│   └── vite.config.js
├── videos/                    # Recorded videos
├── uploads/                   # Uploaded videos
├── instance/                  # Database files
├── run.bat                    # Startup script
└── README.md
```

## API Endpoints

### Camera Control
- `POST /api/camera/start` - Start camera
- `POST /api/camera/stop` - Stop camera
- `GET /api/camera/status` - Get camera status

### Recording
- `POST /api/recording/start` - Start recording
- `POST /api/recording/stop` - Stop recording

### Alerts
- `GET /api/alerts` - Get alert history
- `GET /api/alerts/unacknowledged` - Get unacknowledged alerts
- `POST /api/alerts/:id/acknowledge` - Acknowledge alert

### Statistics
- `GET /api/statistics` - Get activity statistics
- `GET /api/activity-logs` - Get activity log history

### Videos
- `GET /api/videos` - List all videos
- `POST /api/videos/upload` - Upload video for analysis
- `GET /api/videos/:id` - Download video file

## WebSocket Events

### Client → Server
- `connect` - Establish connection
- `disconnect` - Close connection
- `request_frame` - Request video frame

### Server → Client
- `video_frame` - Live video frame data
- `new_alert` - New alert notification
- `activity_update` - Activity status update
- `browser_notification` - Browser notification
- `video_processed` - Video processing complete
- `alert_acknowledged` - Alert acknowledged

## Troubleshooting

### Camera not starting
- Ensure no other application is using the camera
- Check camera permissions in browser
- Try restarting the backend server

### No alerts being generated
- Check detection thresholds in `config.py`
- Ensure pose landmarks are being detected
- Verify camera has clear view of patient

### Video upload fails
- Check file size (must be < 100MB)
- Verify file format (MP4, AVI, MOV, MKV)
- Ensure sufficient disk space

### Frontend not connecting to backend
- Verify backend server is running on port 5000
- Check CORS settings in `app.py`
- Clear browser cache and reload

## Privacy & Security

- All video processing is done locally
- No data is sent to external servers
- Videos are stored locally in the project directory
- Ensure proper patient consent before deployment
- Implement authentication for production use

## Recent Updates

### ✨ Latest Features
- **Liquid Glass UI**: Modern glassmorphism design with frosted glass effects
- **Video Preview**: Preview uploaded videos before processing
- **Voice Announcements**: Real-time audio alerts for critical events
- **Enhanced Analytics**: Improved charts and data visualization
- **Responsive Design**: Optimized for all screen sizes

## Future Enhancements

- [ ] Multi-patient monitoring
- [ ] Mobile app integration
- [ ] Advanced ML models for better accuracy
- [ ] Cloud storage integration
- [ ] Historical data export (CSV, PDF)
- [ ] Custom alert rules and thresholds
- [ ] Integration with medical systems (HL7, FHIR)
- [ ] User authentication and role-based access
- [ ] Multi-language support

## License

This project is for educational and research purposes.

## Support

For issues or questions, please check the troubleshooting section or review the code documentation.

---

**Note**: This system is designed for monitoring and alerting purposes. It should not replace professional medical care or supervision.
