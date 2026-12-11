# AI Real-Time Gym Coach

An end-to-end computer vision and generative AI fitness assistant that streams live webcam video in the browser, tracks 33 body pose landmarks in real time, counts repetitions, evaluates exercise form, delivers spoken coaching cues, and logs workout history.

---

## Key Features

- **Real-Time Browser Pose Tracking:** Streams live webcam video via `streamlit-webrtc` and runs MediaPipe `PoseLandmarker` (`pose_landmarker_full.task`) in `VIDEO` mode.
- **5 Exercise Detectors:** Modular biomechanical detectors built on `BaseExercise` (`SquatDetector`, `PushUpDetector`, `BicepsCurlDetector`, `ShoulderPressDetector`, `LungesDetector`) using vector angle calculations and finite-state rep counting.
- **Proactive AI Voice Coaching:** Uses Groq (`llama-3.3-70b-versatile`) to generate 10–15 word coaching cues and `gTTS` to speak them aloud with a 5-second cooldown for ongoing form checks.
- **Workout Planning & Persistence:** Configure target sets and reps per set in the sidebar, monitor live joint angles and form status, and review daily aggregated workout history stored in SQLite (`data.db`).
- **Landing Page:** Includes a static HTML5/CSS3 showcase page in `LandingPage/`.

---

## Supported Exercises & Form Diagnostics

| Exercise | Detector | Tracked Metrics | Form Issues Detected |
| :--- | :--- | :--- | :--- |
| **Squats** | `SquatDetector` | `knee_angle`, `back_angle`, `depth_status` | Insufficient depth (`TOO HIGH`), forward lean (`back_angle < 130°`) |
| **Push-ups** | `PushUpDetector` | `elbow_angle`, `body_alignment`, `hip_status` | `Poor Form` alignment, `SAGGING` hips, `PIKED UP` hips |
| **Biceps Curls (Dumbbell)** | `BicepsCurlDetector` | `elbow_angle`, `shoulder_status`, `swing_status` | Torso `SWINGING`, `ELBOW DRIFTING` |
| **Shoulder Press** | `ShoulderPressDetector` | `elbow_angle`, `extension_status`, `back_arch_status` | `Excessive Arch`, `Slight Arch` |
| **Lunges** | `LungesDetector` | `front_knee_angle`, `torso_angle`, `balance_status` | `OFF BALANCE` posture |

---

## Tech Stack

- **Computer Vision:** MediaPipe `0.10.14`, OpenCV (`opencv-python-headless`)
- **LLM & Voice:** Groq API (`llama-3.3-70b-versatile`), `gTTS`
- **Web App & Streaming:** Streamlit `1.54.0`, `streamlit-webrtc` `0.64.5`
- **Data & Storage:** Pandas `2.2.3`, SQLite3

---

## Project Structure

```text
ai-gym-coach/
├── Main App/
│   ├── main.py                                  # Streamlit UI, sidebar planner, WebRTC & history
│   ├── requirements.txt                         # Python dependencies
│   ├── packages.txt                             # System packages (for Linux / Streamlit Cloud)
│   ├── .env.example                             # Example environment variables
│   ├── core/
│   │   └── base_exercise.py                     # BaseExercise ABC & joint-angle math
│   ├── detectors/                               # Squat, Push-up, Curl, Press, Lunge detectors
│   ├── ml_models/
│   │   └── pose_landmarker_full.task            # Pre-trained MediaPipe PoseLandmarker
│   ├── services/
│   │   ├── auth/login_wall.py                   # Username-based login gate
│   │   ├── coaching/                            # LLMCoach (Groq), TextToSpeech (gTTS), VoicePipeline
│   │   ├── config/workout_config.py             # Exercise options, pose connections, LLM prompt
│   │   ├── persistence/exercise_repository.py   # SQLite schema & daily aggregation queries
│   │   ├── state/session_defaults.py            # Streamlit session state defaults
│   │   ├── tracking/metrics.py                  # Thread-safe UI metric sync & event triggers
│   │   ├── ui/style_loader.py                   # Custom CSS & local font injection
│   │   └── vision/exercise_video_processor.py   # WebRTC VideoProcessorClass & HUD overlays
│   └── static/                                  # Custom CSS and fonts
├── LandingPage/                                 # Static HTML5/CSS3 marketing page
├── AI_Gym_Coach_Project_Report.pdf              # Visual project portfolio PDF
├── .gitignore
└── README.md
```

---

## Local Setup & Run Instructions

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd ai-gym-coach/"Main App"
```

### 2. Create a virtual environment and install dependencies
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure your Groq API key
Create a `.env` file (or set the environment variable / Streamlit secrets):
```bash
cp .env.example .env
# Edit .env and set GROQ_API_KEY=your_actual_groq_api_key
```

### 4. Run the Streamlit app
> Run from inside the `Main App/` directory so relative paths to `ml_models/` and `static/` resolve correctly.

```bash
streamlit run main.py
```

---

## Deployment Notes (Streamlit Community Cloud)
- Set **Main file path** to `Main App/main.py` (or deploy with `Main App` as the app root so `requirements.txt` and `packages.txt` are picked up automatically).
- Add `GROQ_API_KEY` in **App Settings → Secrets**.
