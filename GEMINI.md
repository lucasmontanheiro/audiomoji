# AudioMoji

A modern web-based voice recorder that allows users to insert "voice emojis" (sound effects) in real-time while recording a message.

## Features

- **One-Tap Recording**: Start recording your voice with a single tap.
- **Real-Time Voice Emojis**: A grid of emoji buttons that trigger specific sounds.
- **Integrated Mixing**: The triggered sounds are mixed directly into the voice recording.
- **Modern Mobile UI**: Designed with a sleek, mobile-first interface featuring app-like buttons.
- **Instant Playback**: Review the mixed recording immediately after stopping.
- **Downloadable Audio**: Save the final recording to your device.

## How it Works

1. **Start**: Tap the "Start Recording" button.
2. **Interact**: While speaking, tap any emoji button (e.g., 😂, 😮, 🎸) to inject that sound into the recording.
3. **Stop**: Tap "Stop" to finish the recording.
4. **Result**: Listen to the final audio which contains both your voice and the triggered emojis at the exact moments you pressed them.

## Technical Details

- **Web Audio API**: Used for low-latency sound playback and real-time mixing.
- **MediaRecorder API**: Used to capture the mixed output stream.
- **Lucide Icons**: For modern, clean UI elements.
- **Tailwind CSS / Modern CSS**: For a polished, responsive design.
