# Ghostwriter for Real Conversations

> Generate replies in your own tone. No more ghosting. No more burnout.

## The Problem
People are burned out. Ghosting is everywhere. We all have messages we don’t know how to reply to — from recruiters, HR, friends, or family. **What if you could generate a reply in *your* tone, with the right intent?**

## The Solution
Ghostwriter is a **local-first** web app that:
- Lets you upload your past messages (Slack, Gmail, WhatsApp, etc.)
- Trains on *your* tone and style
- Generates replies for any situation: "I need to say no", "Reply like me but more polite", etc.
- Works offline, no cloud required

## MVP Features
- ✅ Upload past messages (TXT/CSV)
- ✅ Tone sliders: casual, polite, assertive, apologetic
- ✅ Simulated generation (static prototype)
- 🚀 Roadmap: Ollama integration, real embeddings, OAuth for Gmail/Slack

## Tech Stack
- **Frontend:** HTML, Bootstrap, JavaScript
- **Backend:** Flask (Python)
- **AI:** Ollama (local LLM), Sentence Transformers (embeddings)

## How to Run
```bash
# Clone
git clone https://github.com/femirins/ghostwriter.git
cd ghostwriter

# Install
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Run
python app.py
```

Open [http://localhost:5000](http://localhost:5000)

## Screenshots
![Upload Screen](static/screenshot-upload.png)
![Generate Screen](static/screenshot-generate.png)

## Why This Matters
- **Privacy:** Your messages never leave your machine.
- **Empathy:** Replies sound like *you*, not a robot.
- **Productivity:** No more staring at blank reply boxes.

## License
MIT