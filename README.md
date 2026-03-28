# GP Appointment Optimiser (Hackathon Project)

This demo shows how to use the hackathon stack:
- **Lovable** – quick frontend
- **OpenClaw** – WhatsApp/Telegram agent
- **FLock.io** – LLM (optional)
- **Guppy / Selene** – quantum‑assisted optimisation
- **Anyway** – agent‑payment trace
- **OpenMail** – email updates
- **ElevenLabs** – optional voice

## Folder structure
```
gp_appointment_optimizer/
├── backend.py               # Flask API exposing /schedule and /optimise
├── quantum_opt.py           # Guppy/Selene optimisation logic
├── requirements.txt         # Python deps
├── data/
│   ├── patients.json        # mock patient register
│   └── schedule.json        # current slot assignment (updated by optimiser)
├── lovable/
│   ├── index.html           # simple calendar UI
│   └── package.json         # optional npm scripts
└── openclaw_skill/
    └── index.js             # OpenClaw skill for Telegram/WhatsApp
```

## Quick start

1. **Prepare environment**
   ```bash
   git clone <this-repo>
   cd gp_appointment_optimizer
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Start the backend**
   ```bash
   python backend.py   # runs on http://127.0.0.1:5000
   ```

3. **Run the Lovable UI**
   ```bash
   cd lovable
   npm install   # if you want npm, or just serve with Python:
   cd ..
   python -m http.server 8080 --directory lovable
   # open http://127.0.0.1:8080 in browser
   ```

4. **Start OpenClaw**
   ```bash
   curl -fsSL https://get.openclaw.ai | bash   # install CLI
   openclaw start   # launches gateway on http://127.0.0.1:59062
   ```
   - In the OpenClaw UI, load the skill from `openclaw_skill/`.
   - Connect a Telegram (or WhatsApp) bot.

5. **Use it**
   - In Telegram, send to the bot: `optimise Friday diabetes clinic`.
   - The bot will call the backend, run the quantum‑assisted optimiser,
     update `data/schedule.json`, and reply with a score improvement.
   - Reload the Lovable page (http://127.0.0.1:8080) to see the before/after schedule.

6. **Optional extras**
   - Add FLock.io LLM call inside the skill for richer language understanding.
   - Hook Anyway trace endpoint (see code comments) to bill each optimisation run.
   - Use OpenMail to email the GP after optimisation.
   - Use ElevenLabs TTS to send voice reminders to patients.

## Notes for the hackathon
- All patient data is mock; replace `data/patients.json` with a real (de‑identified) extract if available.
- The quantum part is a proof‑of‑concept using Selene’s emulator; swap in a real QAOA/VQE on Helios when you have access.
- Lovable can be re‑prompted to fancier UI if desired.

Happy hacking!
