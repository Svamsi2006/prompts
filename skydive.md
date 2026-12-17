# Freefall Easy Setup Guide (Mac & Windows) — Safe Dry-Run Edition

A beginner-friendly, zero-jargon setup guide to try **[Freefall](https://freefall.run/)** — the open-source (MIT, 17k+ GitHub stars) alternative to OpenAI Skydive — starting with a **safe `--dry-run` test** before letting it control your mouse or keyboard.

* **Official Website:** https://freefall.run/
* **Official GitHub Repo:** https://github.com/walidboulanouar/freefall (by Walid Boulanouar)
* **Free Gemini API Key:** https://aistudio.google.com/apikey

---

## 1. Honest Reality Check: Freefall vs. OpenAI Skydive

Before installing, here is what you actually get (no hype):

| Feature | OpenAI Skydive | Freefall (Open Source) |
| :--- | :--- | :--- |
| **App Cost** | Paid — ChatGPT Pro (\$100 / \$200 / \$500 per month) or Business Premium (\$100/user/mo yearly, \$125/mo) | Free (\$0, MIT License) — Bring Your Own API Key |
| **Usage Limits** | \~5 hrs/wk (Pro 100), 10 hrs/wk (Pro 200), 25 hrs/wk (Pro 500) | Depends on your API provider or local hardware |
| **AI Brain** | GPT-6.1 Terra (built-in) | Gemini, OpenAI, Claude, OpenRouter, or Local Ollama |
| **Platform** | macOS only (Windows coming soon) | macOS 14+ (official app) & Windows 10/11 (early preview) |

> \[!NOTE\] **The Free-Tier Catch:** Google Gemini's free tier (`gemini:gemini-3.1-flash-lite`) handles both screen planning and voice at ₹0 to start, but hits **rate limits** if you run heavy multi-step tasks. Other APIs like Anthropic Claude and OpenRouter handle screen planning only — they do not include built-in voice transcription.

---

## 2. Step 0: Get Your Free Gemini API Key (2 Minutes)

1. Open [Google AI Studio API Keys](https://www.google.com/search?q=https%3A%2F%2Faistudio.google.com%2Fapikey) and sign in with your Google account.
2. Click **Create API Key** and copy it somewhere safe.
3. Want to test with **zero API key**? Skip this step and use the offline `fake:demo` command below.

---

## 3. Windows 10 / 11 Setup (Early Preview — Single Copy-Paste)

Open **PowerShell** (press `Win`, type `PowerShell`, press Enter) and run each block one by one.

### Step 1: Install Python 3.12 & Git (Skip if already installed)

```powershell
winget install -e --id Python.Python.3.12; winget install -e --id Git.Git
```

*(Close and reopen PowerShell after installing Python/Git so the new commands load.)*

### Step 2: Clone, Install & Run Health Check

```powershell
git clone https://github.com/walidboulanouar/freefall; cd freefall; py -3.12 -m venv .venv; .\.venv\Scripts\pip.exe install -e ".[voice]"; .\.venv\Scripts\python.exe -m freefall.cli doctor
```

### Step 3: Run a Safe Dry-Run First (No Real Clicks)

Replace `PASTE_YOUR_KEY_HERE` with your Gemini API key. `--dry-run` only plans the steps without touching your mouse or keyboard:

```powershell
$env:GEMINI_API_KEY="PASTE_YOUR_KEY_HERE"; .\.venv\Scripts\python.exe -m freefall.cli run --dry-run --provider gemini:gemini-3.1-flash-lite --decider local --text "Open Notepad"
```

**Want to test offline without any API key?**

```powershell
.\.venv\Scripts\python.exe -m freefall.cli run --dry-run --provider fake:demo --decider local --text "Open Notepad"
```

### Step 4: Launch the Floating Voice & Mouse Window (Optional Live Mode)

Once the dry-run works cleanly, launch the floating voice interface:

```powershell
$env:GEMINI_API_KEY="PASTE_YOUR_KEY_HERE"; .\.venv\Scripts\python.exe run_gemini.py
```

> \[!TIP\] For your first few live runs, **untick** `Live mouse & keyboard` and `Auto-allow all actions`. Approve each step manually with **`F9` (Allow)** or **`F8` (Refuse)**.

---

## 4. macOS 14+ Setup (Official App)

### Option A: One-Line Installer (Easiest)

Open **Terminal** and paste:

```bash
curl -fsSL https://freefall.run/install.sh | sh
```

### Option B: Clone & Build from GitHub

```bash
git clone https://github.com/walidboulanouar/freefall && cd freefall && make app && open app/build/Freefall.app
```

### First-Time macOS Permissions Checklist

1. If macOS blocks the first launch, go to **System Settings → Privacy & Security → Open Anyway**.
2. Grant all **4 required permissions** when prompted:
   * Screen Recording
   * Accessibility
   * Input Monitoring
   * Microphone
3. Run a quick diagnostic check in Terminal if anything fails:

```bash
freefall doctor
```

---

## 5. Which Model Should You Pick?

| Provider | Model / Example | Screen Planning | Built-in Voice | Cost & Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** | `gemini:gemini-3.1-flash-lite` | Yes | Yes | ₹0 free tier to start; hits rate limits on heavy runs |
| **OpenAI** | `openai:gpt-4o` + `gpt-4o-mini-transcribe` | Yes | Yes | Paid API; reliable multi-step accuracy |
| **Claude / OpenRouter** | Claude / OpenRouter models | Yes | No | Paid API; screen planning only (no built-in STT/voice) |
| **Local (Ollama / LM Studio / vLLM)** | `ollama:<model>` | Yes | Local / Separate | ₹0, zero rate limits, private; needs strong RAM/GPU |
| **Offline Demo** | `fake:demo` | Simulated | No | ₹0, no API key needed — best for testing install |

---

## 6. Mandatory Safety Brakes

> \[!WARNING\] **Never** run desktop AI agents on banking apps, password managers, crypto wallets, or online exams.

* **Emergency Stop:** Press **`Esc` twice within 1 second** to kill all actions immediately.
* **Instant Pause:** Moving your physical mouse or pressing a key pauses the agent.
* **Manual Approval (Windows):** Use **`F9`** to allow and **`F8`** to refuse individual actions.
* **Always Test Safe First:** Use `--dry-run` before switching to live mouse and keyboard control.
