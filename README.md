# CodeViz ⚡ — Step-by-Step Code Visualizer

A NeetCode-style code visualizer powered by **Groq + Llama 3.3 70B**.  
Supports **12 programming languages** with auto-detection.

## Features
- ▶ Step-by-step execution trace
- 📊 Variable tracking with animations
- 🔢 Array visualization (compare / swap / pivot / sorted)
- 📚 Call stack display
- 🖥 Console output tracking
- 🤖 AI chat assistant (ask questions about the code)
- 🌐 Auto language detection (Python, JavaScript, TypeScript, Java, C++, C, Go, Rust, Ruby, Swift, Kotlin, C#)

## Setup

1. Get a **free** Groq API key at 👉 https://console.groq.com
2. Open `codeviz-groq.html` in any text editor (Notepad, VS Code)
3. Find this line:
   ```javascript
   const GROQ_API_KEY = 'YOUR_GROQ_API_KEY_HERE';
   ```
4. Replace `YOUR_GROQ_API_KEY_HERE` with your actual Groq API key
5. Save the file and open it in your browser

## Usage

1. Select a language from the header (or let it auto-detect)
2. Paste your code in the editor
3. Click **▶ Visualize**
4. Use **Next →** / **← Prev** / **⏵ Play** to step through

## ⚠️ Security Note

**Never commit your API key to GitHub.**  
Always keep `YOUR_GROQ_API_KEY_HERE` as the placeholder in the file you push.  
Store your real key only locally on your machine.

## Tech Stack

- Pure HTML + CSS + JavaScript (no frameworks)
- Groq API (`llama-3.3-70b-versatile` model)
- Google Fonts (JetBrains Mono + Outfit)
