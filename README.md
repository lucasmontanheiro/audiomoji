# 🎙️ AudioMoji

AudioMoji is a modern, mobile-first web application that lets you record voice messages and inject fun "voice emojis" (sound effects) in real-time. Whether you want to add a laugh track to a joke, a dramatic "wow," or a funky guitar riff, AudioMoji mixes everything together into a single downloadable audio file.

![AudioMoji Preview](https://via.placeholder.com/400x800.png?text=AudioMoji+UI+Preview) *Placeholder for App Screenshot*

## ✨ Features

- **🔴 One-Tap Recording**: Simple, intuitive interface to start capturing your voice instantly.
- **🎭 Real-Time Voice Emojis**: A grid of emoji buttons (😂, 😮, 🎸, 👏, etc.) that trigger high-quality sound effects.
- **🎛️ Live Mixing**: Sounds are mixed directly into the audio stream as you record, using the Web Audio API.
- **📱 Modern Mobile UI**: A sleek, "app-like" interface featuring:
  - Glass-morphism effects.
  - Smooth scale animations on button taps.
  - A real-time recording visualizer and timer.
  - Responsive design that looks great on any device.
- **🔁 Instant Playback**: Review your mixed recording immediately after finishing.
- **💾 Easy Download**: Save your creation as a high-quality WebM/Opus audio file.

## 🚀 How It Works

1. **Start**: Tap the **"Start Recording"** button. The app will request microphone access.
2. **Interact**: While speaking, tap any of the emoji buttons. The sound effect will play through your speakers (so you can hear it) and be mixed into the recording at that exact moment.
3. **Stop**: Tap **"Stop Recording"** when you're done.
4. **Result**: Use the built-in player to listen to your masterpiece, then click **"Download Message"** to save it.

## 🛠️ Technical Stack

- **Frontend**: HTML5, Tailwind CSS for styling.
- **Audio Processing**: 
  - **Web Audio API**: Handles the complex routing, real-time mixing of microphone input and sound buffers, and low-latency playback.
  - **MediaRecorder API**: Captures the mixed `MediaStreamDestination` into a recordable blob.
- **Icons**: Custom SVG icons and Emoji symbols.
- **Fonts**: Inter via Google Fonts.

## 📁 Project Structure

```text
audiomoji/
├── index.html        # Main application logic and UI
├── GEMINI.md         # Project documentation (internal)
├── README.md         # This file
└── sounds/           # Local sound effect assets
    ├── clap_425663.mp3
    ├── laugh_557526.wav
    └── wow_167355.mp3
```

## 🛠️ Getting Started

Since AudioMoji is a static web application, there is no complicated setup!

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/audiomoji.git
    cd audiomoji
    ```
2.  **Open in Browser**:
    Simply open `index.html` in any modern web browser (Chrome, Firefox, Safari, or Edge).

    *Note: For the best experience and to ensure all features (like microphone access) work correctly, it is recommended to serve the file via a local web server.*

    **Using Python:**
    ```bash
    python3 -m http.server 8000
    ```
    Then visit `http://localhost:8000`.

## 📜 Credits

- Sound effects sourced from [Freesound.org](https://freesound.org).
- UI inspired by modern iOS/Android recording apps.

---

Made with ❤️ for fun voice messaging.
