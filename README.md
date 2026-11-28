# 🎵 Musify — Emotion-Based Music Player

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Kivy](https://img.shields.io/badge/Kivy-2.x-5C6BC0?logo=kivy&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)

**Musify reads your facial expression and builds a playlist to match your mood.** Point the camera at yourself, and a Keras emotion-detection model classifies what it sees — then Musify queues songs from its library that fit that emotion. Upbeat tunes for joy, something softer when you're down. On-device, private by design: your face never leaves your machine.

> The Flutter twin of this idea lives in [Music_App](https://github.com/musharrafhamraz/Music_App) (camera + TFLite, on-device). This repo is the original Python/Kivy version.

## ✨ Features

- 🎭 **Real-time emotion detection** — webcam + Keras model (`EmotionDetectionModel.h5`, ~15 MB) classifies facial expressions live
- 🎶 **Mood-matched playlists** — songs from `song_data.csv` are recommended per detected emotion
- ▶️ **Full music player** — play, pause, browse and search your local library
- 🖼️ **Clean Kivy UI** — separate screens for camera, player, recommendations and song lists (`.kv` layouts)
- 🔒 **Privacy-first** — detection runs locally; no cloud, no account

## 🛠️ Tech stack (verified from the repo)

| Piece | What |
|---|---|
| App framework | **Kivy** (`musify.py`, `main.kv`, `camera.kv`, `player.kv`, `song_recommend.kv`) |
| Emotion model | **Keras/TensorFlow** — `EmotionDetectionModel.h5` |
| Vision | **OpenCV** (camera capture) |
| Data | `song_data.csv` — song library with emotion tags |
| UI assets | Poppins fonts, `images/` (listen.png, musify.png, song_logo.png) |

## 🚀 How to run

```bash
git clone https://github.com/musharrafhamraz/AI-Music-App-with-Emotion-Detection-.git
cd AI-Music-App-with-Emotion-Detection-

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

python musify.py
```

1. Grant camera permission when asked.
2. Look at the camera — Musify detects your emotion and suggests a playlist.
3. Play, skip, or browse songs from the player screen.

## 📁 Project structure

```
AI-Music-App-with-Emotion-Detection-/
├── musify.py                  # App entry point
├── main.kv                    # Main layout
├── camera.kv                  # Camera / emotion-detection screen
├── player.kv                  # Music player screen
├── song_recommend.kv          # Recommendation screen
├── EmotionDetectionModel.h5   # Trained Keras emotion model (~15 MB)
├── song_data.csv              # Song library
├── images/                    # listen.png, musify.png, song_logo.png
├── Poppins-Bold.ttf
└── Poppins-Light.ttf
```

## 🤝 Contributing

Issues and pull requests welcome — especially a `requirements.txt`, a model card for `EmotionDetectionModel.h5` (architecture, training data, accuracy), and mobile packaging notes.
