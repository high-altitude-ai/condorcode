# CondorCode 🦅

> **CLI coding agent powered by local LLMs — a fully offline alternative to Claude Code**
> 🚧 **Concept / design document** — the code for this project is not published yet. This README describes the target design.

[![Python](https://img.shields.io/badge/Python-3.12-3572A5?style=flat-square&logo=python)](https://python.org)
[![Ollama](https://img.shields.io/badge/Ollama-compatible-black?style=flat-square)](https://ollama.ai)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Design_stage-yellow?style=flat-square)]()

CondorCode is an open-source CLI coding agent that runs **entirely on your machine** using local LLMs via Ollama or LM Studio. Inspired by the architecture of Claude Code, it has been redesigned from the ground up to work with open-source models — no API key, no cloud, no cost.

---

## ✨ Features

- **100% local** — works with Ollama, LM Studio, or any OpenAI-compatible backend
- **File-aware** — reads, writes and diffs files in your project
- **Shell execution** — runs commands and feeds output back to the model
- **Multi-turn sessions** — persistent context across the whole conversation
- **Interactive diff** — review changes before they're applied
- **Model-agnostic** — tested with Qwen2.5-Coder, DeepSeek-Coder-V2, CodeLlama, Mistral
- **Streaming output** — token-by-token display like a real terminal agent

---

## 🚀 Quickstart

```bash
# 1. Clone
git clone https://github.com/high-altitude-ai/condorcode
cd condorcode

# 2. Install
pip install -e .

# 3. Pull a model (Ollama)
ollama pull qwen2.5-coder:14b

# 4. Run
condorcode --model qwen2.5-coder:14b --dir ./my_project
```

---

## 🧠 Supported Models

| Model | Size | Best for |
|---|---|---|
| `qwen2.5-coder:14b` | 14B | General coding, refactoring |
| `deepseek-coder-v2:16b` | 16B | Complex architecture tasks |
| `codellama:13b` | 13B | Fast, low RAM usage |
| `mistral:7b` | 7B | Quick edits, minimal hardware |

---

## 📁 Project Structure

```
condorcode/
├── condorcode/
│   ├── __init__.py
│   ├── agent.py          # Core agent loop
│   ├── tools/
│   │   ├── file_ops.py   # Read / write / diff
│   │   ├── shell.py      # Command execution
│   │   └── search.py     # Grep / find in project
│   ├── llm/
│   │   ├── ollama.py     # Ollama backend
│   │   └── lmstudio.py   # LM Studio backend
│   ├── session.py        # Multi-turn context management
│   └── cli.py            # Entrypoint
├── tests/
├── pyproject.toml
└── README.md
```

---

## ⚙️ Configuration

```toml
# condorcode.toml
[llm]
backend = "ollama"          # ollama | lmstudio
model = "qwen2.5-coder:14b"
base_url = "http://localhost:11434"
temperature = 0.2
context_window = 32768

[agent]
max_iterations = 40
auto_apply = false          # Ask before writing files
stream = true

[tools]
allow_shell = true
shell_timeout = 30
max_file_size_kb = 512
```

---

## 📡 Usage Examples

```bash
# Refactor a module
condorcode "Refactor auth.py to use dependency injection"

# Fix a bug
condorcode "The login function fails when email has uppercase — fix it"

# Add a feature
condorcode "Add rate limiting to all FastAPI endpoints using slowapi"

# Review code
condorcode --readonly "Review this codebase and list potential issues"
```

---

## 🔧 Requirements

- Python 3.12+
- [Ollama](https://ollama.ai) or [LM Studio](https://lmstudio.ai)
- 8GB RAM minimum (14B model: 16GB recommended)

---

## 🤝 Contributing

PRs welcome. Open an issue first for major changes.

---

## 📄 License

MIT — Guillaume Marty · [high-altitude-ai](https://github.com/high-altitude-ai)
