# Blog Writing Agent (BWA)

An AI agent that turns a single topic into a fully written, optionally illustrated, optionally research-backed blog post — built with **LangGraph**, **LangChain**, and **OpenAI**, with a **Streamlit** web UI on top.

Give it a topic. It plans the sections, writes them in parallel, decides if it needs to search the web for current facts, decides if it needs diagrams, generates them, and saves everything as a ready-to-publish Markdown file.

---

## What it does

1. **Routes** the topic — decides whether it's a timeless/evergreen subject or one that needs current, real-world facts.
2. **Researches** (only if needed) — searches the web via Tavily and turns raw results into clean, citable evidence.
3. **Plans** — an orchestrator step designs a full blog outline: title, audience, tone, and 5–9 sections, each with a goal, bullet points, and a target word count.
4. **Writes** — multiple "worker" AI calls write every section **in parallel**, each grounded in the plan (and evidence, if research was used).
5. **Illustrates** (optional) — decides where diagrams would help, generates them with Google Gemini, and embeds them into the document.
6. **Delivers** — saves the final Markdown file (and any images), downloadable as a single `.md` or a zipped bundle.

---

## Tech stack

| Tool | Role |
|---|---|
| [LangGraph](https://langchain-ai.github.io/langgraph/) | Orchestrates the multi-step, parallel AI workflow as a state graph |
| [LangChain](https://python.langchain.com/) | Standardized interface for talking to LLMs and tools |
| [OpenAI API](https://platform.openai.com/) (`gpt-4.1-mini`) | Generates the plan and the written content |
| [Google Gemini](https://ai.google.dev/) (`gemini-2.5-flash-image`) | Generates blog diagrams/images |
| [Tavily](https://tavily.com/) | Web search for current-events research |
| [Pydantic](https://docs.pydantic.dev/) | Structured, validated schemas for AI outputs (plans, tasks, evidence, image specs) |
| [Streamlit](https://streamlit.io/) | Web UI for running the agent without touching code |
| [pandas](https://pandas.pydata.org/) | Table rendering inside the UI |
| `python-dotenv` | Loads API keys from a local `.env` file |

---

## Project structure

```
.
├── tavily_test.ipynb              # Scratch notebook: sanity-checks the Tavily search tool
├── 1_bwa_basic.ipynb              # v1: minimal orchestrator → workers → reducer pipeline
├── 2_bwa_improved_prompting.ipynb # v2: same pipeline, much stronger structured prompts
├── 3_bwa_research.ipynb           # v3: adds router + web research (Tavily) before planning
├── 4_bwa_research_fine_tuned.ipynb# v4: adds date-aware recency filtering for research
├── 5_bwa_image.ipynb              # v5: adds AI-generated images via Gemini
├── bwa_backend.py                 # Final, production-ready version — all features combined
├── bwa_frontend.py                # Streamlit web app that runs bwa_backend.py
└── README.md
```

The numbered notebooks are a progression — each one builds on the last. `bwa_backend.py` is the final, cleaned-up version that the Streamlit app actually runs.

---

## How it works (architecture)

```
   START
     │
     ▼
   ROUTER  ──►  "Does this topic need current web facts?"
     │
     ├── no  ───────────────────────────┐
     │                                  │
     └── yes                            │
     ▼                                  │
  RESEARCH  ──► Tavily search           │
     │           → clean evidence list  │
     ▼                                  │
     └──────────────► ORCHESTRATOR ◄────┘
                            │
                            ▼  "Plan: title + 5–9 sections"
                  ┌─────────┼─────────┐
                  ▼         ▼         ▼
              WORKER 1  WORKER 2  WORKER 3   ...  (run in parallel,
                  │         │         │            one per section)
                  └─────────┼─────────┘
                            ▼
                    REDUCER (subgraph)
                 merge → decide images → generate images
                            │
                            ▼
                     final blog.md (+ images/)
                            │
                            ▼
                           END
```

This is a **fan-out / fan-in** pattern: one orchestrator plans the work, many workers execute pieces of it concurrently, and a reducer step merges everything back together — implemented in LangGraph using `Send()` for dynamic parallel dispatch and an `operator.add`-based reducer field to safely collect results without any writer overwriting another.

---

## Setup

### 1. Clone and create a virtual environment

```bash
git clone <your-repo-url>
cd <your-repo-folder>
python -m venv venv
source venv/bin/activate     # on Windows: venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install langgraph langchain langchain-openai langchain-community \
            pydantic python-dotenv streamlit pandas \
            google-genai
```

> If you have a `requirements.txt`, just run `pip install -r requirements.txt` instead.

### 3. Set up your API keys

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_key_here
TAVILY_API_KEY=your_tavily_key_here
GOOGLE_API_KEY=your_google_genai_key_here
```

- `OPENAI_API_KEY` — required, powers the planning and writing.
- `TAVILY_API_KEY` — optional; without it, research is skipped automatically (the agent still works, just without live web facts).
- `GOOGLE_API_KEY` — optional; only needed if you want AI-generated images.

---

## Running it

### Option A — Streamlit web app (recommended)

```bash
streamlit run bwa_frontend.py
```

This opens a browser tab where you can:
- Enter a topic and an "as-of" date
- Watch the graph run step-by-step live
- Browse the generated **Plan**, **Evidence** (sources used), **Markdown Preview**, and **Images**
- Download the finished blog as Markdown or a zipped bundle (Markdown + images)
- Reload any previously generated blog from the sidebar

### Option B — Run a notebook directly

Open any of the numbered notebooks in Jupyter and run all cells top to bottom, e.g.:

```python
out = app.invoke({"topic": "Write a blog on Self Attention", "sections": []})
print(out["final"])
```

### Option C — Use the backend as a Python module

```python
from bwa_backend import app
from datetime import date

out = app.invoke({
    "topic": "Latest developments in AI agents",
    "mode": "",
    "needs_research": False,
    "queries": [],
    "evidence": [],
    "plan": None,
    "as_of": date.today().isoformat(),
    "recency_days": 7,
    "sections": [],
    "merged_md": "",
    "md_with_placeholders": "",
    "image_specs": [],
    "final": "",
})

print(out["final"])
```

---

## Output

Each run produces:
- A Markdown file named after the blog title (e.g. `self_attention_explained.md`) in the project folder
- If images were generated, an `images/` folder alongside it, referenced by relative paths inside the Markdown

---

## Notes & limitations

- If `TAVILY_API_KEY` is missing, research is silently skipped — the agent falls back to writing from the model's own knowledge.
- If `GOOGLE_API_KEY` is missing or image generation fails, the blog is still produced; failed image slots are replaced with a visible "image generation failed" note instead of breaking the run.
- Parallel workers may finish out of order — sections are explicitly sorted by their task ID before being merged, so output ordering is always correct regardless of completion order.

---
