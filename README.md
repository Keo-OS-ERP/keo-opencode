<p align="center">
  <a href="https://github.com/your-org/keo-opencode">
    <picture>
      <source srcset=".github/assets/logo-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset=".github/assets/logo-light.svg" media="(prefers-color-scheme: light)">
      <img src=".github/assets/logo-light.svg" alt="Keo OpenCode logo" width="220">
    </picture>
  </a>
</p>
<p align="center">The open-source AI coding &amp; business automation agent for the Keo OS ecosystem.</p>
<p align="center">
  <a href="https://github.com/your-org/keo-opencode/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/your-org/keo-opencode?style=flat-square" /></a>
  <a href="https://github.com/your-org/keo-opencode/actions/workflows/ci.yml"><img alt="CI Status" src="https://img.shields.io/github/actions/workflow/status/your-org/keo-opencode/ci.yml?style=flat-square&branch=main" /></a>
  <a href="https://github.com/your-org/keo-opencode/issues"><img alt="Issues" src="https://img.shields.io/github/issues/your-org/keo-opencode?style=flat-square" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="#features">Features</a> |
  <a href="#installation">Installation</a> |
  <a href="#agents">Agents</a> |
  <a href="#contributing">Contributing</a>
</p>

---

### Overview

**Keo OpenCode AI Agent** is an open-source, modular AI agent built in Python to assist developers and businesses with code generation, tool calling, and workflow automation. While it runs standalone for any developer, it is also designed to integrate smoothly with **Keo OS** (our AI-powered web ERP & Business Operating System).

### Features

- **Tool Calling & Modular Architecture** — Clean function-calling engine built with Python, Pydantic, and OpenAI-compatible APIs.
- **Multi-Agent Ready** — Start with a single core agent and plug in specialized subagents (Invoice, Email, Calling, and Code Review).
- **Safe Sandbox Execution** — Preview changes and require approval before modifying files or running shell commands.
- **Keo OS Compatible** — Built to power custom ERP fields, invoice extraction, template edits, and automated data mapping.

---

### Installation

#### Prerequisites
- Python **3.11+**
- Git
- An OpenAI-compatible API key

#### Setup from Source

```bash
# 1. Clone the repository
git clone [https://github.com/your-org/keo-opencode.git](https://github.com/your-org/keo-opencode.git)
cd keo-opencode

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install openai pydantic python-dotenv

# 4. Configure environment variables
cp .env.example .env
# Open .env and add your OPENAI_API_KEY
