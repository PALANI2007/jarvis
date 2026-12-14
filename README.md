[README.md](https://github.com/user-attachments/files/36344572/README.md)
# 🤖 JARVIS – Python Voice Assistant

JARVIS is a Python-based voice assistant that listens to spoken commands, responds using text-to-speech, and performs simple everyday tasks. It features a futuristic green graphical interface built with OpenCV.

## ✨ Features

- 🎙️ Voice recognition using Google Speech Recognition
- 🔊 Voice responses using pyttsx3
- 🕒 Announces the current system time
- 🌐 Opens Google and YouTube using voice commands
- 🎵 Opens Spotify in the default web browser
- 🖥️ Green JARVIS-style graphical interface
- 💬 Handles unrecognized commands
- 🔌 Voice-controlled shutdown of the assistant

## 🛠️ Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Core programming language |
| SpeechRecognition | Speech-to-text conversion |
| pyttsx3 | Text-to-speech conversion |
| OpenCV | Graphical interface |
| NumPy | Image array creation |
| datetime | Current time retrieval |
| webbrowser | Opening websites |
| PyAudio | Microphone input support |

## ⚙️ How It Works

```text
User Voice Input
       ↓
Speech Recognition
       ↓
Command Processing
       ↓
Perform Requested Action
       ↓
Voice Response + GUI Update
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3
- Working microphone and speakers
- Internet connection for Google speech recognition and online services
- Desktop environment with GUI support

### 1. Install dependencies

Open a terminal in the project folder and run:

```bash
pip install SpeechRecognition pyttsx3 opencv-python numpy PyAudio
```

### 2. Run the application

```bash
python jarvis.py
```

JARVIS will announce its activation and start listening for commands. On some operating systems, PyAudio or pyttsx3 may require additional system dependencies.

## 🎤 Supported Voice Commands

| Voice Command | Action |
| --- | --- |
| `What is the time?` | Announces the current time |
| `Open YouTube` | Opens YouTube |
| `Open Google` | Opens Google |
| `Play music` | Opens Spotify in the browser |
| `Who are you?` | Introduces JARVIS |
| `Bye` or `Exit` | Stops the assistant |

## 📂 Project Structure

```text
JARVIS-Voice-Assistant/
├── jarvis.py     # Main application
└── README.md     # Project documentation
```

## 📌 Current Limitations

- The assistant supports predefined commands rather than general-purpose conversation.
- Google speech recognition requires an internet connection and sends audio to Google's recognition service.
- The music command opens Spotify but does not automatically start playback.

## 🔮 Future Enhancements

- AI chatbot integration
- Weather and news updates
- Reminder and alarm features
- Improved animated user interface
- Additional voice commands
- Offline speech recognition

## ⭐ Support

If you find this project useful, consider giving the repository a star on GitHub.
