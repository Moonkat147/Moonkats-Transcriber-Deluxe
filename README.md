
🌙 Moonk@t Transcriber Deluxe

AI-Powered Whisper Transcription Suite — GPU Acceleration • VAD • Audio Cleanup • Streamlit UI • SRT Output

Moonk@t Transcriber Deluxe is a next-generation local transcription engine built for creators, researchers, and power-users who need fast, accurate, and offline audio → text conversion.

Powered by:

OpenAI Whisper

CUDA GPU acceleration (auto-detect)

Voice Activity Detection (VAD)

Audio cleanup pipeline

Automatic SRT subtitle generation

Streamlit graphical UI

Local or remote Whisper endpoints

Fallback logic + safety execution

This is a full production-ready transcription tool designed for clarity, speed, and creative workflow.

🚀 Features
🔥 GPU Whisper Engine

Automatically detects CUDA

Falls back to CPU safely

Handles large audio files without freezing

🔊 Advanced Audio Processing

Noise reduction

Silence trimming

Normalization

16kHz conversion

Smart chunking

🎤 Intelligent VAD Pipeline

Removes dead space and splits audio into meaningful segments.

📄 Multi-Format Export

.txt

.srt

cleaned transcript

diarization-friendly format

💻 Streamlit UI

A clean, simple, fast graphical interface:

Drag & drop

Model selection

Progress tracking

Output preview

Auto-save

🌐 Local + Remote Whisper

Point the app at your local installation or a remote server — your choice.

📦 Installation
Linux (.deb installer)

Download:
➡️ installers/moonkat-transcriber.deb

Then run:

sudo dpkg -i moonkat-transcriber.deb

Windows (.exe installer)

Download:
➡️ installers/moonkat-transcriber.exe
Run normally.

🛠 Developer Installation
git clone https://github.com/Moonkat147/moonkat-transcriber-deluxe
cd moonkat-transcriber-deluxe
pip install -r requirements.txt
streamlit run app/moonkat_app.py

🧠 Architecture Overview
Audio File
   ↓
Audio Cleaner → VAD Engine → Whisper Transcriber → Output Formatter
   ↓                                          ↓
Chunks                                   .SRT + .TXT output


Modular design makes it easy to replace components (audio cleaner, Whisper engine, etc.)

📂 Project Structure
moonkat-transcriber-deluxe/
│
├── app/
│   └── moonkat_app.py
│
├── installers/
│   ├── moonkat-transcriber.deb
│   └── moonkat-transcriber.exe
│
├── examples/
│   ├── input_example.wav
│   ├── output_example.srt
│   └── screenshots/
│       ├── ui.png
│       └── settings.png
│
├── requirements.txt
└── README.md

🧪 Example Output
1
00:00:02,000 --> 00:00:06,500
Welcome to the Moonk@t Transcriber Deluxe demo.

2
00:00:07,000 --> 00:00:10,000
This is an example using VAD + Whisper Medium.

🛠 Planned Features

GPU dispatch control

Whisper-large-v3 support

Speaker diarization

Batch folder transcription

Web-based WASM runtime (browser mode)

Export to .vtt

🧑‍💻 Author

Moonkat147
Custom automation developer • AI tinker • Tech alchemist
GitHub: https://github.com/Moonkat147

🌀 Designed for clarity, built for speed, powered by curiosity. 🌀
