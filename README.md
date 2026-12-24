<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c13e571c-9f25-40ab-9637-27a3f4430415">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/user-attachments/assets/586da450-bd46-417e-a391-903ea2ea87d2">
    <img src="https://github.com/user-attachments/assets/586da450-bd46-417e-a391-903ea2ea87d2" width="420" alt="Keo OpenCode">
  </picture>
</p>

<h3 align="center">The Open-Source AI Coding & Business Automation Agent.</h3>

<p align="center">
  An intelligent, modular AI agent built for developers and businesses, powering the next generation of automation across the Keo OS ecosystem.
</p>

<p align="center">
  <a href="https://github.com/webctrlspace-org/keo-opencode/blob/main/LICENSE"><img src="https://img.shields.io/github/license/webctrlspace-org/keo-opencode?style=flat-square" alt="License"></a>
  <a href="https://github.com/webctrlspace-org/keo-opencode/stargazers"><img src="https://img.shields.io/github/stars/webctrlspace-org/keo-opencode?style=flat-square" alt="Stars"></a>
  <a href="https://github.com/webctrlspace-org/keo-opencode/forks"><img src="https://img.shields.io/github/forks/webctrlspace-org/keo-opencode?style=flat-square" alt="Forks"></a>
  <a href="https://github.com/webctrlspace-org/keo-opencode/issues"><img src="https://img.shields.io/github/issues/webctrlspace-org/keo-opencode?style=flat-square" alt="Issues"></a>
  <a href="https://github.com/webctrlspace-org/keo-opencode/pulls"><img src="https://img.shields.io/github/issues-pr/webctrlspace-org/keo-opencode?style=flat-square" alt="Pull Requests"></a>
</p>

<p align="center">
  <a href="https://github.com/webctrlspace-org/keo-opencode/actions"><img src="https://img.shields.io/github/actions/workflow/status/webctrlspace-org/keo-opencode/ci.yml?branch=main&style=flat-square&label=build" alt="Build"></a>
  <a href="https://discord.gg/YOUR_INVITE_CODE"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=flat-square&logo=discord" alt="Discord"></a>
  <a href="https://github.com/sponsors/webctrlspace-org"><img src="https://img.shields.io/badge/Sponsor-Keo%20OS-EA4AAA?style=flat-square&logo=githubsponsors" alt="Sponsor"></a>
  <a href="https://www.buymeacoffee.com/YOUR_USERNAME"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Us-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>
</p>

<p align="center">
  <a href="#features">Features</a> |
  <a href="#installation">Installation</a> |
  <a href="#agents">Agents</a> |
  <a href="#keo-os-integration">Keo OS Integration</a> |
  <a href="#contributing">Contributing</a>
</p>

---

## Overview

**Keo OpenCode AI Agent** is an open-source, modular AI agent built with Python to assist developers and businesses with intelligent code generation, tool calling, and workflow automation.

Designed for flexibility and extensibility, Keo OpenCode can operate independently or integrate with **[Keo OS ERP](https://github.com/webctrlspace-org)**, our AI-powered Business Operating System.

Our goal is to bring AI-powered intelligence into everyday development and business workflows through specialized agents, intelligent automation, and seamless integrations.

## Features

- **AI-Powered Code Generation** – Generate, understand, modify, and improve code using AI.
- **Tool Calling & Modular Architecture** – Extensible function-calling engine built with Python, Pydantic, and OpenAI-compatible APIs.
- **Multi-Agent Architecture** – Designed to support specialized agents for coding, invoicing, email, calling, and code review.
- **Safe Execution Environment** – Preview changes and request approval before modifying files or executing shell commands.
- **Workflow Automation** – Automate repetitive development and business tasks.
- **Keo OS Integration** – Designed to power ERP automation, invoice extraction, template editing, and intelligent data mapping.
- **API Flexibility** – Support OpenAI-compatible model providers.
- **Open Source** – Community-driven development with extensible architecture.

## Keo OS Integration

Keo OpenCode is part of the broader Keo OS ecosystem.

[Keo OS ERP](https://github.com/webctrlspace-org) aims to bring business operations into one intelligent platform.

Keo OpenCode helps extend that vision through AI-powered assistance and automation.

Potential integration areas include:

| Module | AI Capabilities |
| --- | --- |
| Accounting & Finance | Invoice extraction and financial assistance |
| Sales & CRM | Customer insights and workflow automation |
| Inventory | Product information and data mapping |
| Human Resources | Employee workflow assistance |
| Payroll | Payroll data assistance |
| Business Intelligence | Report analysis and insights |
| Development | Code generation and code review |
| Workspace | Intelligent task automation |

## Installation

### Prerequisites

- Python **3.11 or higher**
- Git
- An OpenAI-compatible API key

### Setup from Source

```bash
# 1. Clone the repository
git clone https://github.com/webctrlspace-org/keo-opencode.git

# 2. Navigate to the project
cd keo-opencode

# 3. Create a virtual environment
python -m venv .venv

# 4. Activate the virtual environment

# Linux / macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

# 5. Install dependencies
pip install -r requirements.txt

# If requirements.txt is not available yet:
pip install openai pydantic python-dotenv
```

### Environment Configuration

Create your environment configuration file:

```bash
cp .env.example .env
```

Configure your API credentials inside `.env`:

```env
OPENAI_API_KEY=your_api_key_here
```

For compatible providers, configure the appropriate API base URL and model according to your provider's documentation.

**Important:** Never commit API keys, passwords, or other secrets to GitHub.

## Agents

Keo OpenCode is designed around a modular agent architecture.

The goal is to support specialized agents for different tasks while maintaining a unified AI-powered experience.

### Core Agents

| Agent | Purpose |
| --- | --- |
| Build | Code generation, editing, and development |
| Plan | Code analysis, exploration, and planning |
| General | Complex searches and multi-step tasks |

### Specialized Agents

The architecture is designed to accommodate additional agents:

- **Invoice Agent** – Invoice extraction and processing assistance.
- **Email Agent** – Intelligent email workflows.
- **Calling Agent** – Communication workflow assistance.
- **Code Review Agent** – Code analysis and review.
- **Business Agent** – ERP and business workflow automation.

Agent availability depends on the implementation and configuration of each module.

## Documentation

Documentation and setup instructions will be maintained alongside the project.

- [GitHub Repository](https://github.com/webctrlspace-org/keo-opencode)
- [Report a Bug](https://github.com/webctrlspace-org/keo-opencode/issues)
- [Request a Feature](https://github.com/webctrlspace-org/keo-opencode/issues)
- [View Discussions](https://github.com/webctrlspace-org/keo-opencode/discussions)

## Community

We believe great software is built together.

Join the community, share ideas, report issues, and help us build the future of AI-powered development and business automation.

<p align="center">
  <a href="https://discord.gg/YOUR_INVITE_CODE">
    <img src="https://img.shields.io/badge/Join%20Our%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord" />
  </a>
</p>

## Contributing

We welcome contributions from developers, AI enthusiasts, and open-source contributors.

You can contribute by:

- Reporting bugs and issues.
- Suggesting new features.
- Improving documentation.
- Optimizing existing functionality.
- Developing new agents and tools.
- Submitting pull requests.

Before contributing, please read our contribution guidelines.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your changes.
5. Submit a pull request.

We appreciate every contribution that helps improve Keo OpenCode.

## Support the Project

Keo OpenCode is built with a vision of making AI-powered development and business automation more accessible.

If you find this project useful, consider supporting its development.

<p align="center">
  <a href="https://github.com/sponsors/webctrlspace-org">
    <img src="https://img.shields.io/badge/Become%20a%20Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Become a Sponsor" />
  </a>
  &nbsp;
  <a href="https://www.buymeacoffee.com/YOUR_USERNAME">
    <img src="https://img.shields.io/badge/Buy%20Us%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy Us a Coffee" />
  </a>
</p>

Your support helps us:

- Improve AI agent capabilities.
- Develop new integrations.
- Maintain infrastructure.
- Improve documentation.
- Build a stronger open-source community.

Every contribution makes a difference. ❤️

## License

This project is distributed under the license specified in the [LICENSE](LICENSE) file.

## About Keo OS

**Keo OS ERP** is an AI-first software initiative building next-generation business operating systems and intelligent enterprise solutions.

We believe the future of business software lies in connected systems, intelligent automation, and accessible AI technology.

<p align="center">
  <strong>Keo OS</strong>
  <br />
  Building Smarter Businesses with AI.
  <br /><br />
  <a href="https://github.com/webctrlspace-org">GitHub Organization</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/webctrlspace-org/keo-opencode">Keo OpenCode</a>
</p>

---

<p align="center">
  Made with ❤️ by the Keo OS Community.
</p>
