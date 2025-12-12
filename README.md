Jarvis – Voice Assistant (Python)
Jarvis is a Python-based voice assistant capable of listening to voice commands, opening websites, playing music, fetching news, and generating AI responses using Google Gemini.
It works similarly to assistants like Alexa or Google Assistant.

🚀 Features
🎤 Voice Recognition


Activates when the user says "Jarvis".


Uses speech_recognition to process voice commands.


🗣 Text-to-Speech
Supports two TTS engines:


pyttsx3 (offline, older method)


gTTS + pygame (default method for clearer voice output)


🌐 Web Browsing
Jarvis can open:


Google


Facebook


LinkedIn


Instagram


YouTube


🎵 Music Playback
Says “play song-name” to play music using a custom musicLibrary.py file containing links.
📰 Latest News
Fetches top headlines using NewsAPI.org.
🤖 AI Assistant (Gemini API)
If the command doesn’t match predefined actions, Jarvis sends it to Gemini for an intelligent response.

📁 Project Structure
project/
│-- jarvis.py
│-- musicLibrary.py
│-- README.md


📦 Requirements
Install all dependencies:
pip install speechrecognition pyttsx3 pygame gTTS requests google-generativeai

You also need to install the microphone backend:
pip install pyaudio


🔑 Required API Keys
News API
Replace this inside the code:
newsapi = "API_KEY_HERE"

Get your key from: https://newsapi.org/

⚙️ How It Works
1️⃣ Start Jarvis
When the script runs:
Initializing Jarvis...
Listening...

2️⃣ Wake Word Detection
Jarvis activates only when you say:
"Jarvis"
3️⃣ Give a Command
Examples:
CommandAction"open google"Opens Google"open youtube"Opens YouTube"play kesariya"Plays a song via musicLibrary.py"news"Reads today's headlinesAny other questionGemini will answer it

🧠 AI Processing
The function handling AI responses:
aiProcess(command)

Uses Gemini 2.5 Flash to generate replies.

🎶 Music Library Format
musicLibrary.py should look like this:
music = {
    "kesariya": "https://youtube.com/...",
    "shapeofyou": "https://youtube.com/..."
}


▶️ Run the Assistant
python jarvis.py

Speak "Jarvis", wait for confirmation, then give commands.

🛠 Troubleshooting
❗ Microphone Timeout
Increase:
timeout=3
phrase_time_limit=3

❗ PyAudio Installation Error
On Windows:
pip install pipwin
pipwin install pyaudio


