# Getting Started — step by step

A beginner-friendly guide to run Proposal Copilot on your own computer.

> ✅ **Works on the latest Python (incl. 3.14).**
> Use the **`requirements-lite.txt`** install in Step 4 — it's verified to
> install on Python 3.10–3.14 using ready-made files only (no compiler, no
> admin rights). This is the recommended path, especially on locked-down
> work computers where you can't install anything.
>
> Only the *optional* full knowledge-base feature (`requirements.txt`) needs
> Python 3.10–3.12, because PyTorch lags new Python releases. You do **not**
> need it to run the app.

---

## Step 0: Install the tools (free)

1. **VS Code** — https://code.visualstudio.com/
2. **Python** — https://www.python.org/downloads/ (any version **3.10 or newer**,
   including the latest **3.14**, works with the lite install).
   - On the first install screen, **tick "Add python.exe to PATH"**.
   - (No admin rights? Choose **"Install for me only"** / **Customize installation**.)
3. **Node.js (LTS)** — https://nodejs.org/

Then **restart your computer** once.

> 🔒 **On a locked-down work computer that already has Python and won't let you
> install anything?** That's fine — just use the Python that's already there
> (3.10+). The lite install in Step 4 needs no extra downloads or admin rights.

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
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements-lite.txt
copy .env.example .env
```

- Uses whatever Python you have (3.10+, including 3.14). (Mac/Linux: use
  `python3 -m venv .venv` and `source .venv/bin/activate`.)
- `requirements-lite.txt` is a fast, compiler-free install that works on the
  newest Python. For the optional knowledge-base retrieval feature, use
  `requirements.txt` instead (needs Python 3.10–3.12 and the Qdrant database).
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
| `Failed building wheel for ...` / `link.exe not found` | You're using the **full** `requirements.txt` on the newest Python. Use `pip install -r requirements-lite.txt` instead (works on 3.14), or use Python 3.10–3.12 for the full set. |
| `python` not recognized | Reinstall Python with **Add to PATH** ticked, restart PC. |
| `npm` not recognized | Reinstall Node.js, restart PC. |
| activate script error | `Set-ExecutionPolicy -Scope Process Bypass`, then retry. |
| Site loads but can't generate | Missing/wrong OpenRouter key in `backend\.env`. |
| "Backend offline" badge | The backend (left terminal) isn't running. |
| "KB empty — using seed patterns" | Normal. Retrieval/evidence activate only when the Qdrant database is attached. |

> Both terminals must stay open at the same time. Everyone needs their **own**
> OpenRouter key in their **own** `backend\.env` — never commit `.env` to GitHub
> (it's already ignored).
