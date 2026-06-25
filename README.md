# 🏋️ AI Gym Trainer

An AI-powered virtual fitness coach built using **Python, Streamlit, MediaPipe, OpenCV, and Groq AI**. The application performs real-time pose estimation, counts exercise repetitions, analyzes posture, tracks workout progress, and provides personalized voice coaching using an AI language model.

---

## 🚀 Features

- 🔐 User Authentication
- 🎥 Real-time Webcam-based Exercise Detection
- 🤖 AI Pose Estimation using MediaPipe
- 📊 Automatic Repetition Counting
- ✅ Posture Correction & Form Analysis
- 💪 Supports Multiple Exercises
- 📈 Workout Progress Tracking
- 🗣️ AI Voice Coaching using Groq LLM + Google Text-to-Speech
- 💾 Persistent Workout History
- 🎨 Interactive Streamlit Dashboard
- 🏗️ Modular Project Architecture

---

## 🛠️ Technologies Used

- Python
- Streamlit
- OpenCV
- MediaPipe
- NumPy
- Pandas
- Groq API
- Google Text-to-Speech (gTTS)
- SQLite
- streamlit-webrtc
- python-dotenv

---

## 📂 Project Structure

```
AI_Gym_Trainer/
│
├── main.py
├── services/
│   ├── auth/
│   ├── coaching/
│   ├── config/
│   ├── persistence/
│   ├── state/
│   ├── tracking/
│   ├── ui/
│   └── vision/
│
├── ml_models/
├── static/
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/AI_Gym_Trainer.git
```

### Navigate to the Project

```bash
cd AI_Gym_Trainer
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Virtual Environment

Windows

```bash
.venv\Scripts\activate
```

Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run main.py
```

---

## 📌 Supported Exercises

- Squats
- Push-ups
- Lunges
- Bicep Curls

*(More exercises can be added easily using the modular architecture.)*

---

## 🧠 AI Features

- Real-time body landmark detection
- Pose estimation using MediaPipe
- Automatic repetition counting
- Exercise posture analysis
- AI-generated workout guidance
- Voice feedback for better user experience

---

## 📊 Workflow

1. User logs into the application.
2. Selects an exercise.
3. Webcam captures live video.
4. MediaPipe detects body landmarks.
5. Exercise repetitions are counted automatically.
6. Posture is analyzed continuously.
7. AI coach provides personalized guidance.
8. Workout statistics are saved for future reference.

---

## 📈 Future Improvements

- More exercise support
- Workout recommendation system
- Diet recommendation using AI
- Mobile application
- Leaderboard and achievements
- Wearable device integration
- Cloud database support
- Exercise performance analytics

---

## 👨‍💻 Author

**Pawan Srinivas Gatla**

- LinkedIn: https://www.linkedin.com/in/pawan-g-077207238
- GitHub: https://github.com/pawan7323

---

## 📄 License

This project is intended for educational and portfolio purposes.
