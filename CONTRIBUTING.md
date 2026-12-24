<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c13e571c-9f25-40ab-9637-27a3f4430415">
<source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/586da450-bd46-417e-a391-903ea2ea87d2">
<img src="https://github.com/user-attachments/assets/586da450-bd46-417e-a391-903ea2ea87d2" width="420" alt="Keo OpenCode">
</picture>
</p>

# Contributing to Keo OpenCode

Thank you for your interest in contributing to **Keo OpenCode**! We welcome contributions from developers, AI enthusiasts, and open-source contributors of all experience levels.

Whether you're fixing a bug, adding a new specialized agent, improving documentation, or proposing a feature, your help makes the Keo OS ecosystem stronger.

---

## Ways to Contribute

- **Report Bugs**: Found an issue? Open a bug report with clear reproduction steps.
- **Suggest Features**: Have an idea for a new agent, tool, or integration? Open a feature request or start a discussion.
- **Improve Documentation**: Fix typos, clarify setup steps, or add usage examples.
- **Write Code**: Fix open issues, optimize existing agents, or build new tools and integrations.
- **Review Pull Requests**: Help review code and provide constructive feedback.

---

## Development Setup

### Prerequisites

- **Python 3.11+**
- **Git**
- An **OpenAI-compatible API key** (for testing agents locally)

### Local Setup

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/keo-opencode.git](https://github.com/YOUR_USERNAME/keo-opencode.git)
   cd keo-opencode

```

3. **Add the upstream remote**:
```bash
git remote add upstream [https://github.com/webctrlspace-org/keo-opencode.git](https://github.com/webctrlspace-org/keo-opencode.git)

```


4. **Create and activate a virtual environment**:
```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

```


5. **Install dependencies**:
```bash
pip install -r requirements.txt

```


*(If `requirements.txt` is not yet present in your branch, install the core dependencies directly: `pip install openai pydantic python-dotenv`.)*
6. **Configure environment variables**:
```bash
cp .env.example .env

```


Update `.env` with your local API credentials. **Never commit `.env`, API keys, tokens, or other secrets.**

---

## Branching & Commit Guidelines

### Branch Naming

Create a new branch from `main` for every change:

* Features: `feat/short-description` (e.g., `feat/invoice-agent-validation`)
* Bug fixes: `fix/short-description` (e.g., `fix/tool-call-timeout`)
* Documentation: `docs/short-description` (e.g., `docs/update-setup-guide`)
* Refactors / Maintenance: `chore/short-description` or `refactor/short-description`

### Commit Messages

We recommend following the [Conventional Commits](https://www.conventionalcommits.org/) style:

* `feat: add tax calculation helper to Invoice Agent`
* `fix: handle missing API base URL gracefully`
* `docs: add local setup instructions for Windows`
* `refactor: simplify tool schema generation`

Keep commits focused, atomic, and descriptive.

---

## Coding Standards

* Follow **PEP 8** conventions for Python code.
* Use **type hints** and **Pydantic models** for tool inputs, outputs, and agent configurations.
* Keep agents and tools **modular**—each specialized agent (Invoice, Email, Calling, Code Review, etc.) should live in its own focused module.
* Avoid hardcoding API keys, model names, or environment-specific paths.
* Ensure any file-modifying or shell-executing tool respects the safe execution / approval flow.

---

## Submitting a Pull Request

1. **Sync with upstream** before opening your PR:
```bash
git fetch upstream
git rebase upstream/main

```


2. **Test your changes** locally to ensure existing functionality still works.
3. **Push your branch** to your fork:
```bash
git push origin feat/short-description

```


4. **Open a Pull Request** against `main` on `webctrlspace-org/keo-opencode`.
5. In your PR description, clearly explain:
* **What** changed and **why**.
* Any related issue number (e.g., `Closes #12`).
* How you tested the change.



---

## Reporting Issues

When opening an issue on [GitHub Issues](https://github.com/webctrlspace-org/keo-opencode/issues), please include:

* A clear, descriptive title.
* Steps to reproduce the problem.
* Expected vs. actual behavior.
* Your environment details (OS, Python version, provider/model used).
* Relevant error logs or tracebacks (**redact any API keys or sensitive data**).

---

## Code of Conduct

Be respectful, collaborative, and constructive in all issues, discussions, and pull requests. Everyone is here to learn and build great open-source software together.

---

## Questions?

If you're unsure about where to start or want to discuss an architectural idea before writing code, open a topic in [GitHub Discussions](https://github.com/webctrlspace-org/keo-opencode/discussions).

Thank you for contributing to **Keo OpenCode**!
