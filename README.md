# AI Doctor 2.0: Multimodal Voice & Vision Assistant

An AI-powered medical diagnostic assistant that uses Computer Vision and Voice synthesis to simulate professional medical consultations.

## 🚀 Features
- **Vision Recognition**: Analyzes medical images (skin, rashes, etc.) using Groq's Llama-Vision models.
- **Voice Interaction**: Transcribes patient queries using Whisper-v3 and responds with human-like voice synthesis via ElevenLabs.
- **Interactive UI**: Seamless web interface built with Gradio for intuitive image uploads and microphone input.

## 🛠️ Tech Stack
- **AI/LLM**: Groq (Llama-3-Vision/Llama-4), OpenAI Whisper-v3
- **Voice**: ElevenLabs API
- **UI**: Gradio
- **Core**: Python, FFmpeg, Pydub, SpeechRecognition

## ⚙️ Setup
### 1. Prerequisites
- **Install FFmpeg**: Required for audio processing.
- **Install PortAudio**: Required for microphone recording.

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/divyankarun/Multimodal-AI-Doctor-Assistant.git
cd Multimodal-AI-Doctor-Assistant

# Install dependencies
pip install -r requirements.txt
```

### 3. API Keys
Create a `.env` file and add your keys:
```env
GROQ_API_KEY=your_groq_key
ELEVEN_API_KEY=your_elevenlabs_key
```

## 🖥️ Usage
Run the main application:
```bash
python gradio_app.py
```
Open the provided local URL (usually `http://127.0.0.1:7860`) in your browser.

## 📄 License
MIT License

