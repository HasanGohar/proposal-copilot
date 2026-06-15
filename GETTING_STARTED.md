# Getting Started — step by step

A beginner-friendly guide to run Proposal Copilot on your own computer.

> ⚠️ **IMPORTANT — use Python 3.12, not 3.14.**
> Newer Python versions (3.13/3.14) don't have ready-made library files yet,
> so pip tries to *compile from source* and fails with errors like
> `linker 'link.exe' not found` or `Failed building wheel for pydantic-core`.
> **Install Python 3.12** and you avoid all of that. See Step 0.

---

## Step 0: Install the tools (free)

1. **VS Code** — https://code.visualstudio.com/
2. **Python 3.12** — https://www.python.org/downloads/release/python-3128/
   - Scroll to the bottom, download **"Windows installer (64-bit)"**.
   - On the first install screen, **tick "Add python.exe to PATH"**.
   - (No admin rights? Choose **"Install for me only"** / **Customize installation**.)
3. **Node.js (LTS)** — https://nodejs.org/

Then **restart your computer** once.

> Already have Python 3.13/3.14? You don't need to uninstall it — just *also*
> install 3.12, and we'll point the project at 3.12 using the `py -3.12` command below.

---

## Step 1: Get the code

Go to **https://github.com/HasanGohar/proposal-copilot** → green **`Code`** button →
**Download ZIP** → right-click the ZIP → **Extract All** (e.g. to the Desktop).

---

## Step 2: Open in VS Code

**File → Open Folder…** → choose the extracted **`proposal-copilot`** folder →
click **Yes, I trust the authors** if asked.

---

## Step 3: Open two terminals

**Terminal → New Terminal**, then click the **Split Terminal** icon to get a
second one. Left = backend, Right = frontend.

---

## Step 4: Backend (LEFT terminal)

```powershell
cd backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-lite.txt
copy .env.example .env
```

- `py -3.12` forces Python **3.12** even if 3.14 is also installed. (Mac/Linux:
  use `python3.12 -m venv .venv` and `source .venv/bin/activate`.)
- `requirements-lite.txt` is a fast, compiler-free install. For full
  knowledge-base retrieval later, use `requirements.txt` instead (needs the
  Qdrant database attached).
- Execution-policy error on the activate line? Run once:
  `Set-ExecutionPolicy -Scope Process Bypass` then retry.

### Where the API key goes 🔑

1. In the left sidebar, open **`backend` → `.env`**.
2. Put your OpenRouter key after the `=`:
   ```
   OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxxxxxx
   ```
3. Save with **Ctrl + S**.

Get a free key at **https://openrouter.ai/keys** (it starts with `sk-or-`).
Without a key the site opens but can't write proposals.

Start the backend:
```powershell
python -m app.main
```
✅ Running at **http://localhost:8000**. Leave this terminal open.

---

## Step 5: Frontend (RIGHT terminal)

```powershell
cd frontend
npm install
copy .env.local.example .env.local
npm run dev
```
✅ When it says **Ready**, leave it open.

---

## Step 6: Open the app

Open **http://localhost:3000** in your browser (Ctrl+Click the link in the
terminal). Optional backend test page: **http://localhost:8000/docs**.

Fill the form → **Generate Proposal** → edit/regenerate sections →
**Export Proposal (DOCX)** (saved to the `generated/` folder).

---

## Stopping & restarting

- **Stop:** click each terminal, press **Ctrl + C**.
- **Next time (already installed):**
  - Left: `cd backend` → `.\.venv\Scripts\Activate.ps1` → `python -m app.main`
  - Right: `cd frontend` → `npm run dev`

---

## Troubleshooting

| Problem | Fix |
|--------|------|
| `Failed building wheel for pydantic-core` / `link.exe not found` | You're on Python 3.13/3.14. Install **Python 3.12** and recreate the venv with `py -3.12 -m venv .venv`. |
| `python` not recognized | Reinstall Python with **Add to PATH** ticked, restart PC. |
| `npm` not recognized | Reinstall Node.js, restart PC. |
| activate script error | `Set-ExecutionPolicy -Scope Process Bypass`, then retry. |
| Site loads but can't generate | Missing/wrong OpenRouter key in `backend\.env`. |
| "Backend offline" badge | The backend (left terminal) isn't running. |
| "KB empty — using seed patterns" | Normal. Retrieval/evidence activate only when the Qdrant database is attached. |

> Both terminals must stay open at the same time. Everyone needs their **own**
> OpenRouter key in their **own** `backend\.env` — never commit `.env` to GitHub
> (it's already ignored).
