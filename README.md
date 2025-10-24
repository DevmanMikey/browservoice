# 🎙️ BrowserVoice

**Voice chat with AI — built entirely on [Puter](https://puter.com).**

BrowserVoice is a private, browser-native voice chat that uses your **own Puter account**  
to handle AI chat and voice synthesis — no backend, no data collection, no cloud dependency beyond Puter.

It runs *entirely client-side* inside the Puter environment.

---

## 🚀 Try It

1. **Create a free Puter account** (includes 1 GB of private storage):  
   👉 [https://puter.com/?r=N098QYB0](https://puter.com/?r=N098QYB0)

2. **Launch the app**:  
   👉 [https://puter.com/app/BrowserVoice](https://puter.com/app/BrowserVoice)

BrowserVoice runs only within Puter for now.  
(If opened in a normal browser tab, the Puter SDK will not initialize.)

---

## 🧠 What It Does

- 🎤 Captures your speech locally via the **browser’s Web Speech API**  
- 🧩 Sends the transcript to **Puter’s AI** for chat responses  
- 🗣️ Speaks replies back using **Puter’s neural voices** (`puter.ai.txt2speech()`)  
- ⚙️ Lets you choose model & voice inside a slide-out settings panel  
- 💾 Saves your preferences securely in your Puter account KV storage  
- 🪶 All in one single-file HTML app (yes, the entire UI, logic, and chat loop!)

---

## 🔒 Privacy & Performance

All voice capture and playback happen in your browser — nothing is uploaded for transcription.  
Only your final text input is sent to Puter’s AI model for response.

The **browser’s built-in Web Speech API** offers low latency and wide support,  
but its recognition accuracy is **lower than advanced ASR systems** like Whisper or Deepgram.  
A higher-accuracy variant (using on-device models) is in development,  
though it trades speed for precision.

---

## 🧰 Tech Stack

- **Platform:** [Puter](https://puter.com)  
- **Frontend:** Vanilla JS + TailwindCSS  
- **Voice Input:** Web Speech API  
- **AI Model & Voices:** Puter AI SDK (`puter.ai.chat`, `puter.ai.txt2speech`)  
- **Storage:** Puter KV Store  

---

## 📄 License

MIT License © 2025 [Mike Bentley]
You’re free to use, modify, and remix with attribution.

---

## 🗣️ Credits

Built by [Mike Bentley]
Part of the **DeployVoice** experiments in open, local AI interfaces.  
Powered by [Puter](https://puter.com).
