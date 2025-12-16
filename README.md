# 🧠 Meta-Workflow System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**A structured workflow system for AI Agents** — Enabling AI to work as a productivity assistant with organized knowledge management.

---

## 🎯 What is This?

Meta-Workflow is a collection of reusable workflows designed for AI Agents (like Gemini, Claude, or GPT) to help them:

- **Organize thoughts** into Topics, Plans, and Findings
- **Conduct deep research** with structured methodology
- **Review documents** for blind spots and risks
- **Iterate improvements** through recursive thinking
- **Deploy applications** (specifically Cloudflare) with guided automation

Think of it as an **"Agent Operating System"** — giving AI agents a structured way to manage knowledge and execute tasks.

---

## 📂 Project Structure

```
meta-workflow/
├── .agent/
│   └── workflows/           # All workflow definitions
│       ├── init_project.md
│       ├── create_topic.md
│       ├── create_plan.md
│       ├── create_finding.md
│       ├── discussion_cycle.md
│       ├── deep_research.md
│       ├── deep_thinking_review.md
│       ├── recursive_thinking.md
│       └── cloudflare_automation.md
├── WORKFLOW_DOCUMENTATION.md   # Detailed documentation
└── README.md                   # This file
```

---

## 📋 Available Workflows

| Workflow | Command | Description |
|----------|---------|-------------|
| **Init Project** | `/init_project` | Initialize Agent OS folder structure |
| **Create Topic** | `/create_topic` | Create a new discussion topic |
| **Create Plan** | `/create_plan` | Create an implementation plan |
| **Create Finding** | `/create_finding` | Document bugs/issues found |
| **Discussion Cycle** | `/discussion_cycle` | Discuss and capture key points |
| **Deep Research** | `/deep_research` | Conduct thorough online research |
| **Deep Thinking Review** | `/deep_thinking_review` | Analyze for blind spots & risks |
| **Recursive Thinking** | `/recursive_thinking` | Iterative document improvement |
| **Cloudflare Automation** | `/cloudflare_automation` | End-to-end Cloudflare deployment |

---

## 🚀 Quick Start

### 1. Clone this repository
```bash
git clone https://github.com/YOUR_USERNAME/meta-workflow.git
```

### 2. Copy to your project
```bash
cp -r meta-workflow/.agent YOUR_PROJECT/.agent
```

### 3. Start using with your AI Agent
Tell your AI agent:
```
/init_project
```

This will create the `agent-workspace/` folder structure:
```
agent-workspace/
├── Topic/     # Discussion topics
├── Plan/      # Implementation plans
├── Find/      # Bug reports & issues
└── Log/       # Activity log
```

---

## 🔄 Workflow Relationships

```
                    ┌─────────────────┐
                    │  /init_project  │ (Run once)
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
  │/create_topic│    │ /create_plan│    │/create_find │
  └──────┬──────┘    └─────────────┘    └─────────────┘
         │ (auto-trigger)
         ▼
  ┌──────────────┐
  │/discussion_  │
  │   cycle      │
  └──────────────┘

  ┌──────────────┐     ┌───────────────────┐
  │/deep_research│ ◄── │/deep_thinking_    │
  └──────────────┘     │     review        │
                       └─────────┬─────────┘
                                 │
                                 ▼
                       ┌───────────────────┐
                       │/recursive_thinking│ (Meta-wrapper)
                       └───────────────────┘
```

---

## 💡 Use Cases

### For Knowledge Workers
- **Brainstorming**: Use `/create_topic` to capture and develop ideas
- **Research**: Use `/deep_research` for structured information gathering
- **Planning**: Use `/create_plan` for project roadmaps

### For Developers
- **Bug Tracking**: Use `/create_finding` to document issues
- **Code Review**: Use `/deep_thinking_review` to find blind spots
- **Cloudflare Deployment**: Use `/cloudflare_automation` for guided deploys

### For AI-Assisted Writing
- **Fact Checking**: Use `/recursive_thinking` with standard strategy
- **Document Improvement**: Use `/recursive_thinking` with `/deep_thinking_review`

---

## 🛠️ Customization

### Adding New Workflows

Create a new `.md` file in `.agent/workflows/`:

```yaml
---
description: Short description of what this workflow does
---

1. **Step One**
   - Details...

2. **Step Two**
   - Details...
```

### Workflow Format

Each workflow uses:
- **YAML frontmatter**: Contains `description` for discoverability
- **Markdown body**: Step-by-step instructions for the AI agent

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork this repository
2. Create a new workflow or improve existing ones
3. Submit a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

This system was designed for use with AI coding assistants like:
- Google Gemini (Antigravity)
- Anthropic Claude
- OpenAI GPT

Special thanks to the AI-assisted development community!

---

**Made with 🧠 by humans & AI collaboration**
