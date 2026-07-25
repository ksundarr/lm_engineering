# AGENTS.md

## Cursor Cloud specific instructions

This repo is Ed Donner's **LLM Engineering** course: Jupyter notebooks organized into
`week1`–`week8` folders (plus a few helper `.py` files in `week6`/`week8`). There is **no
test suite, no linter config, and nothing to "build"** — the "application" is Jupyter Lab
running the notebooks. See `README.md` for the full course/setup narrative and API-key details.

### Python environment
- Dependencies live in a virtualenv at `.venv` (Python 3.12), installed from `requirements.txt`
  by the startup update script. Use `.venv/bin/python`, `.venv/bin/jupyter`, etc. (or
  `source .venv/bin/activate`).
- `torch` is installed CPU-only (`torch.cuda.is_available()` is `False`).
- Package versions are **unpinned** in `requirements.txt`, so installed versions are much newer
  than the course originals (e.g. `transformers` 5.x, `langchain` 1.x). A few notebooks written
  against older APIs may need minor tweaks to run against these newer libraries.

### Running the application (Jupyter Lab)
- Start with: `.venv/bin/jupyter lab --no-browser --ip=0.0.0.0 --port=8888 --ServerApp.token='' --ServerApp.password=''`
  then open `http://localhost:8888/lab`.

### LLM access / API keys
- Most notebooks call frontier APIs and expect keys in a `.env` file at the repo root
  (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `HF_TOKEN`). `.env` is gitignored;
  see `README.md`. **No API keys are provided in this environment by default.**
- For keyless local runs, **Ollama** is installed and the small `llama3.2:1b` model is pulled.
  Because systemd is not running in this VM, start the server manually (e.g. in a separate
  terminal / tmux): `ollama serve`. Then point the OpenAI client at it — the course's standard
  pattern: `OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")` and use a local model
  name such as `llama3.2:1b`.
