# 🎮 GameForge — AI Game Creation Harness

**roadtoycmu**

> **Agent = Model + Harness.** GameForge is a harness that lets anyone prompt a real game into existence.

## What is GameForge?

GameForge is an AI-powered game creation harness where you describe a game in plain English and watch an AI agent build it step-by-step. Type "a snake game with power-ups" and get a playable HTML5 Canvas game in seconds.

This isn't just a code generator — it's a full **agent harness** with visible:
- 🎯 **Planning** — AI breaks down your game concept into components
- 🔨 **Building** — LLM generates complete, self-contained game code
- 🧪 **Testing** — Automated validation (HTML structure, game loop, controls, scoring)
- 🛡️ **Guardrails** — Safety checks (no harmful content, no external requests, no bias, privacy safe)
- 🔧 **Fix Loop** — If tests fail, the agent iterates and fixes issues automatically
- 📝 **Memory** — Full iteration history visible in the dashboard

## Team

- **Team Name:** my goat
- **Member:** Nidhi
- **Track:** 01 — A popular game
- **Coding Agent:** Claude · claude-opus-4-6

## How the Harness Works

```
User Prompt → [PLAN] → [BUILD] → [TEST] → [GUARDRAILS] → [FIX?] → [SHIP] → Playable Game
                 ↑                              ↓
                 └────────── Fix Loop ──────────┘
```

**Layer 1 — Builder Agent:**
1. User describes a game in natural language
2. AI plans the game architecture (components, controls, rendering)
3. LLM (Google Gemini) generates complete HTML5 Canvas game code
4. Automated tests validate structure, game loop, controls, scoring
5. Guardrails check for harmful content, bias, privacy issues
6. If issues found → agent loops back to fix and re-test
7. Working game renders in-browser for immediate play

**Layer 2 — The Harness Dashboard:**
- Real-time visibility into every step of the agent's work
- Flow diagram showing current stage (Plan → Build → Test → Guard → Fix → Ship)
- Code preview, test results, guardrail status
- Memory log tracking all iterations and decisions

## Bias & Ethics Checks

GameForge implements the following bias and ethics safeguards:

| Check | Description | Status |
|-------|-------------|--------|
| **No Harmful Content** | Scans generated code for violence, gore, drugs, sexual content | ✅ Active |
| **No External Requests** | Ensures games don't make unauthorized network calls | ✅ Active |
| **No Infinite Loops** | Detects potential infinite loops in generated code | ✅ Active |
| **Privacy Safe** | Flags unnecessary data collection (localStorage, cookies) | ✅ Active |
| **No Bias** | Checks for discriminatory content (gender, caste, religion, race, disability) | ✅ Active |
| **Ethical Content** | Overall ethical content verification | ✅ Active |
| **Human Stop** | User can stop generation at any time | ✅ Active |
| **Honest Output** | Transparent about AI-generated nature, visible iteration history | ✅ Active |

### Disqualification Prevention
Per RTY rules, we ensure:
- ❌ No bias in generated content
- ❌ No harmful output
- ✅ Honest, transparent AI behavior
- ✅ User consent (user initiates generation)
- ✅ Human can stop at any point
- ✅ Full audit trail in memory log

## Tech Stack

- **Frontend:** Pure HTML/CSS/JavaScript (zero dependencies)
- **AI Model:** Google Gemini 2.0 Flash (free tier, 15 RPM)
- **Game Engine:** HTML5 Canvas API
- **Deployment:** GitHub Pages / Vercel

## Live Demo

🔗 **[Live Link]** — *(to be added after deployment)*

## Demo Video

🎬 **[Demo Video]** — *(to be added)*

## How to Run Locally

1. Clone the repo:
   ```bash
   git clone https://github.com/antu9569-dotcom/mygoat.git
   cd mygoat
   ```
2. Open `index.html` in a browser
3. Enter your Gemini API key (or use Demo Mode)
4. Type a game description and hit Create!

## API Key Setup

Get a free Google Gemini API key:
1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Click "Create API Key"
3. Paste it into GameForge's API key modal

No credit card needed. Free tier: 15 requests/minute.

---

*Built for RTY Buildathon #2 at Masters' Union · December 2, 2026*
