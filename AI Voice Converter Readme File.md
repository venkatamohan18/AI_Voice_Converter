# 🎙️ Text-to-Speech & Speech-to-Text Web Application

A user-friendly web application that converts written text into spoken audio and spoken words into text. Built using Python, Flask, and browser-based speech recognition, the project demonstrates the integration of speech processing with web development.

## 📌 Project Overview

The application provides two speech conversion functionalities through a single web interface. It aims to simplify voice-based interaction and support accessibility, hands-free typing, and productivity.

## 🌐 Live Demo

[🚀 Launch AI Voice Converter](https://venkatamohan18.github.io/AI_Voice_Converter/)

## ✨ Features

- **Text-to-Speech (TTS):** Convert entered text into audible speech using pyttsx3.
- **Speech-to-Text (STT):** Convert microphone input into text using the Web Speech API.
- **Speech controls:** Start speech playback and stop speaking.
- **Recording interface:** Start voice recognition and display the recognized text and recording status.
- **English (India):** Speech recognition configured with the `en-IN` language setting.
- **User-friendly interface:** Simple web interface for both conversion modes.

## 🛠️ Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Backend programming |
| Flask | Web server and application routing |
| pyttsx3 | Text-to-speech conversion |
| HTML5 | Web page structure |
| CSS3 | Interface styling |
| JavaScript | User interactions and speech recognition |
| Web Speech API | Browser-based speech-to-text conversion |

## ⚙️ How It Works

### Text-to-Speech

1. The user enters text in the web interface.
2. The application sends the text to the Flask backend.
3. The pyttsx3 engine converts the text into speech.
4. Audio plays on the machine running the Python backend.

### Speech-to-Text

1. The user activates the recording feature.
2. The browser requests microphone permission.
3. The Web Speech API processes the spoken input.
4. The recognized text appears in the web interface.

## 🏗️ Application Architecture

```mermaid
flowchart TD
    A[User] --> B[Web Interface: HTML, CSS, JavaScript]
    B --> C[Text-to-Speech]
    B --> D[Speech-to-Text]
    C --> E[Flask Backend]
    E --> F[pyttsx3 Engine]
    F --> G[Audio Output]
    D --> H[Microphone Input]
    H --> I[Web Speech API]
    I --> J[Recognized Text]
    J --> B
```

## 📂 Project Structure

Typical Flask project layout (adjust filenames to match your repository):

```text
TTS-STT-Web-Application/
├── app.py
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── script.js
└── README.md
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3.12 recommended
- pip package manager
- Google Chrome or another browser supporting speech recognition
- Working microphone and speakers

### Step 1: Clone the repository

```bash
git clone <your-repository-url>
cd TTS-STT-Web-Application
```

Alternatively, download the repository and open its project folder.

### Step 2: Install dependencies

```bash
pip install flask pyttsx3
```

### Step 3: Run the application

```bash
python app.py
```

### Step 4: Open the website

Open the following URL in your browser:

```text
http://127.0.0.1:5000
```

Allow microphone access when prompted to use speech recognition.

## 💡 Use Cases

- Accessibility assistance
- Voice-based note-taking
- Hands-free text entry
- Reading text aloud
- Language learning and pronunciation practice
- Speech-enabled web applications

## ⚠️ Limitations

- Speech recognition depends on browser support and may require an internet connection.
- Recognition accuracy may vary with background noise, pronunciation, and microphone quality.
- pyttsx3 plays audio on the backend machine; remote browser playback would require additional implementation.

## 🔮 Future Enhancements

- Multilingual speech recognition and synthesis
- Voice, speed, and volume customization
- Downloadable audio files and text transcripts
- Improved continuous speech recognition
- Dark mode and responsive design improvements
- Cloud deployment with browser-side audio playback

## 📚 Learning Outcomes

- Python and Flask web application development
- Frontend and backend integration
- Speech synthesis and speech recognition
- JavaScript event handling and browser API integration
- Debugging and dependency management

## 👨‍💻 Author

**Venkata Mohan Kumar**

## ⭐ Support

If you find this project useful, consider giving the repository a star on GitHub.
