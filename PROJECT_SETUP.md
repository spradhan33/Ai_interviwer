# Project Setup Guide — AI Resume Interviewer

This guide documents the local setup, configuration, architecture, verification results, and known issues for the **AI_Interviewer** repository cloned from:

- **Repository:** `https://github.com/sayantanpal11/AI_Interviewer.git`
- **Local Workspace:** `c:\Users\Satyabrata\OneDrive\Desktop\Ai Interviwer`
- **Latest Commit:** `8022aab Update README.md`

> **Note:** No original tracked source files were modified or deleted. All original Git history is preserved.

---

## 1. Prerequisites & Environment

| Tool | Detected Version |
| --- | --- |
| OS | Windows (PowerShell 5.1) |
| Git | `2.52.0.windows.1` |
| Python | `3.13.9` |
| Node.js / npm | `v24.19.0` / `11.17.0` *(not used by this Python project)* |

### Virtual Environment

A project-local Python virtual environment was created at `.venv\` and all packages from `requirements.txt` were installed cleanly.

Installed core package versions:

| Package | Version |
| --- | --- |
| `streamlit` | `1.68.0` |
| `langchain` | `1.7.0` |
| `langchain-core` | `1.9.5` |
| `langchain-groq` | `1.2.1` |
| `langgraph` | `1.3.5` |
| `groq` | `1.7.0` |
| `pypdf` | `7.4.2` |
| `python-dotenv` | `1.2.4` |

To reinstall dependencies from scratch:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

---

## 2. Missing Configuration & Required Credentials

This project requires **one environment variable** (no database credentials or other config files are used):

| Variable | Required | Description |
| --- | --- | --- |
| `GROQ_API_KEY` | **Yes** (mandatory at import time) | Groq API key for `llama-3.3-70b-versatile` inference |

### How to Configure

1. Obtain an API key from [https://console.groq.com](https://console.groq.com).
2. Copy `.env.example` to `.env` in the repository root:
   ```powershell
   Copy-Item .env.example .env
   ```
3. Edit `.env` and replace `your_groq_api_key_here` with your real Groq API key:
   ```env
   GROQ_API_KEY=your_actual_key
   ```
4. Never commit `.env` to Git (`.gitignore` was added to exclude `.env` and `.venv/`).

---

## 3. Running the Project Locally

> **Important (two local caveats):**
> 1. The entrypoint file in the repository is named **`app (1).py`** (not `app.py` as shown in `README.md`).
> 2. On this machine, invoking `.\.venv\Scripts\streamlit.exe` directly is blocked by Windows Application Control policy. Use **`python -m streamlit`** instead.

From the workspace root:

```powershell
.\.venv\Scripts\python.exe -m streamlit run "app (1).py"
```

Then open [http://localhost:8501](http://localhost:8501) in your browser.

Alternative (activating the virtual environment first):

```powershell
.\.venv\Scripts\Activate.ps1
python -m streamlit run "app (1).py"
```

---

## 4. Project Structure & Architecture

```text
AI_Interviewer/
├── app (1).py                         # Main Streamlit UI (3 pages: Upload, Interview, Report)
├── graph/
│   ├── graph_state.py                 # LangGraph TypedDict shared state schema
│   ├── current_question_node.py       # Node: selects current question & increments index
│   ├── next_question_decide_node.py   # Conditional edge: loop to interview or go to report
│   └── interview_graph.py             # Builds & compiles the LangGraph StateGraph
├── modules/
│   ├── pdf_loader.py                  # Extracts plain text from uploaded PDF via pypdf
│   ├── skill_extractor.py             # LLM extracts comma-separated technical skills
│   ├── question_generator.py          # LLM generates 10 interview questions from skills
│   ├── evaluate_answer.py             # LLM scores an answer (0–10 integer via regex)
│   └── final_report.py                # LLM generates strengths, weaknesses & suggestions
├── requirements.txt                   # Unpinned Python dependencies
├── README.md                          # Original project README
├── .env.example                       # Added: template for GROQ_API_KEY (placeholder only)
├── .gitignore                         # Added: ignores .venv/, .env, __pycache__/
└── PROJECT_SETUP.md                   # Added: this setup guide
```

### Execution Flow

1. **Upload page (`page_upload` in `app (1).py`)**
   - User uploads a PDF résumé via `st.file_uploader`.
   - Clicking **Start My Interview** invokes `graph.invoke(...)`.
   - The compiled LangGraph pipeline runs: `START → resume_parser → skill → generate_question → interview → evaluate → (conditional: interview | report) → END`.
   - `app (1).py` resets `result["current_question"] = 0`, stores the state in `st.session_state`, and switches to the Interview page.
2. **Interview page (`page_interview` in `app (1).py`)**
   - Displays one question at a time with a progress bar and `st.chat_input`.
   - On answer submission, calls `evaluate_answer(state)` directly (outside the graph) and advances `q_index`.
   - Supports reviewing previous answers with **Back** / **Next Question →**.
   - On the last question, clicking **Finish & Get My Report** calls `generate_final_report(state)` directly.
3. **Report page (`page_report` in `app (1).py`)**
   - Displays summary stats (average score, question count, strong answers ≥ 7), expandable per-question breakdown, AI feedback report, and a **Start a New Interview** reset button.

---

## 5. Verification Results

| Test | Result | Notes |
| --- | --- | --- |
| `git clone` & history check | **Passed** | All original files and commits intact (`origin` = `sayantanpal11/AI_Interviewer.git`). |
| Virtual environment & `pip install -r requirements.txt` | **Passed** | Installed cleanly with Python `3.13.9`. |
| Syntax check (`py_compile` on all 10 `.py` files) | **Passed** | Exit code `0`. |
| Import `graph.interview_graph` **without** `GROQ_API_KEY` | **Failed (expected)** | Raises `groq.GroqError` at module import time (`modules/evaluate_answer.py:7`). |
| Import & compile graph **with** in-process placeholder key | **Passed** | Compiled with nodes: `__start__`, `resume_parser`, `skill`, `generate_question`, `interview`, `evaluate`, `report`, `__end__`. |
| Unit checks (`interview_node`, `next_question`, `pdf_loader`, mocked `evaluate_answer`) | **Passed** | All assertions passed (blank PDF returned `{'resume_text': ''}`, mocked LLM score parsed as `[8]`). |
| Streamlit `AppTest` **without** `GROQ_API_KEY` | **Failed (expected)** | Crashes on startup with `groq.GroqError`. |
| Streamlit `AppTest` (all 3 pages) **with** placeholder key | **Passed** | 0 exceptions across Upload, Interview (review, input, done), and Report pages. |
| Start via `.\.venv\Scripts\streamlit.exe` | **Failed** | Blocked by Windows Application Control policy. |
| Start via `.\.venv\Scripts\python.exe -m streamlit run "app (1).py"` | **Passed** | `/_stcore/health` returned HTTP `200 ok`; root `/` returned HTTP `200` (`7863` bytes). |
| End-to-end live interview with real PDF + real Groq API | **Not tested** | Requires a valid `GROQ_API_KEY` in `.env`. |

---

## 6. Known Issues & Observations in the Original Repository

No original source code was modified to preserve the upstream architecture and Git history. Keep the following issues in mind:

1. **Missing `GROQ_API_KEY` crashes app at import time:**
   All four LLM modules (`skill_extractor.py`, `question_generator.py`, `evaluate_answer.py`, `final_report.py`) instantiate `ChatGroq(model='llama-3.3-70b-versatile')` at module top level. Without a valid key in `.env` or environment variables, Streamlit fails before rendering the UI.
2. **Entrypoint filename mismatch:**
   The repository contains `app (1).py`, while `README.md` instructs running `streamlit run app.py`.
3. **README clone URL mismatch:**
   `README.md` lists `https://github.com/arnab06082004/ai_resume_interviewer` instead of `https://github.com/sayantanpal11/AI_Interviewer.git`.
4. **Premature report call in `graph.invoke(...)`:**
   On initial upload, `evaluate_answer` returns early because `answers` is empty, but `next_question` still increments `current_question` in a loop (`interview → evaluate → interview ...`) until the last question and then invokes `generate_final_report` with **empty answers and scores**—wasting an LLM call before the user answers anything. Later, `app (1).py` overwrites that report by calling `evaluate_answer` and `generate_final_report` directly.
5. **Unpinned dependencies:**
   `requirements.txt` specifies package names without version pins.
6. **Potential edge cases:**
   - `modules/pdf_loader.py` concatenates `pages.extract_text()` without guarding against `None` on image-only/scanned PDF pages.
   - `app (1).py` renders `question`, user answers, and AI `report` inside HTML strings with `unsafe_allow_html=True` without HTML escaping.
   - Custom CSS defines tokens under `[data-theme="light"]` / `[data-theme="dark"]`, which Streamlit does not automatically set on the page root; visual styling may rely on browser/Streamlit defaults depending on version.

---

## 7. Files Added During Setup

Original tracked files were **not** edited or removed. Only these new untracked files were added:

- `.env.example` — template documenting `GROQ_API_KEY` (placeholder only, no credentials).
- `.gitignore` — prevents committing `.venv/`, `.env`, and Python bytecode caches.
- `PROJECT_SETUP.md` — this documentation file.
- `.venv/` — local Python virtual environment (ignored by `.gitignore`).
