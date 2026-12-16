# AI_Voice_Converter
# 🎙️ AI Voice Converter | Text-to-Speech & Speech-to-Text

## 📌 Project Overview

AI Voice Converter is a web-based application that converts written text into spoken audio (Text-to-Speech) and spoken words into written text (Speech-to-Text).

The application is developed using Python, Flask, HTML, CSS, and JavaScript to provide a simple and user-friendly voice interaction experience.

## 🌐 Live Demo

[🚀 Launch AI Voice Converter](https://venkatamohan18.github.io/AI_Voice_Converter/)

## ✨ Key Features

- 🔊 Text-to-Speech (TTS) conversion
- 🎤 Speech-to-Text (STT) conversion
- 🗣️ Real-time voice recognition
- ⏹️ Stop speaking functionality
- 📝 Automatic speech transcription
- 🎨 User-friendly web interface
- 🔄 Frontend and backend integration

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Web application framework |
| HTML5 | Website structure |
| CSS3 | User interface design |
| JavaScript | Client-side functionality |
| pyttsx3 | Text-to-Speech conversion |
| Web Speech API | Speech-to-Text recognition |

## ⚙️ How It Works

### Text-to-Speech (TTS)

1. The user enters text into the input field.
2. The application processes the text.
3. The text is converted into spoken audio.
4. The user can listen to the generated speech.

### Speech-to-Text (STT)

1. The user activates the microphone.
2. The Web Speech API captures spoken words.
3. Speech recognition converts audio into text.
4. The recognized text is displayed on the website.

## 📊 Application Workflow

```mermaid
flowchart TD
    A[User] --> B[Web Interface]
    B --> C{Select Conversion}
    C --> D[Text-to-Speech]
    C --> E[Speech-to-Text]
    D --> F[Text Input]
    F --> G[Speech Engine]
    G --> H[Audio Output]
    E --> I[Microphone Input]
    I --> J[Web Speech API]
    J --> K[Text Output]
```

## 📂 Project Structure

```text
AI_Voice_Converter/
│
├── app.py
├── index.html
├── style.css
├── script.js
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/venkatamohan18/AI_Voice_Converter.git
```

### 2. Navigate to the project folder

```bash
cd AI_Voice_Converter
```

### 3. Install the required libraries

```bash
pip install flask pyttsx3
```

### 4. Run the Flask application

```bash
python app.py
```

### 5. Open the application

Open the following URL in your browser:

http://127.0.0.1:5000

## 💡 Real-World Applications

- Accessibility tools
- Voice-based assistants
- Educational applications
- Speech transcription
- Hands-free text input
- Language learning applications
- Audio content generation

## 📚 Learning Outcomes

- Python backend development
- Flask web application development
- Speech recognition and speech synthesis
- Frontend and backend integration
- JavaScript API integration
- Debugging and problem-solving

## ⚠️ Limitations

- Speech recognition depends on browser compatibility.
- Microphone permission is required.
- Background noise may affect recognition accuracy.
- Browser-based speech recognition may require internet access.

## 🔮 Future Enhancements

- Multilingual speech recognition
- Voice and language selection
- Audio file downloading
- Speech transcription history
- AI-powered voice assistant integration
- Cloud deployment

## 👨‍💻 Author

**P. Venkata Mohan Kumar**

GitHub: [venkatamohan18](https://github.com/venkatamohan18)

## ⭐ Support

If you find this project useful, consider giving this repository a star!

---

**Developed using Python, Flask and Web Technologies.**
