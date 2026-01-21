# Agent Factory 🏭

> A self-organizing agent team that builds itself — for GitHub Copilot.

[![Powered by GitHub Copilot](https://img.shields.io/badge/Powered%20by-GitHub%20Copilot-blue)](https://github.com/features/copilot)

## Overview

Agent Factory is a meta-approach to AI agents: **agents that recruit agents**. Instead of manually creating specialized agents, you start with two core agents (Tech Lead + HR) who autonomously build your team based on project needs.

## Features

- 🤖 **Self-organizing teams** - Agents identify needs and recruit colleagues
- 🚀 **Autonomous operation** - Tech Lead works independently, minimizing interruptions
- 🎯 **Specialized agents** - Each agent has a clear focus and purpose
- 🔄 **Iterative growth** - Start small, expand as needed
- 👥 **Human in the loop** - You approve all recruitments

## Quick Start

1. **Clone or copy** this repository structure to your project
2. **Start a project**:
   ```
   /start
   ```
3. **Answer the Tech Lead's questions** (brief interview)
4. **Let the team build itself** (autonomous operation)
5. **Choose candidates** when presented with options

## Prompts

| Prompt | Description |
|--------|-------------|
| `/start` | Start new project - Tech Lead interviews you and builds team autonomously |
| `/recruit` | Recruit a new agent to the team |
| `/team` | View current team and their roles |

## Core Agents

### 🎯 Tech Lead
The autonomous project leader who:
- Interviews you briefly about the project
- Identifies what roles are needed
- Creates recruitment orders
- Coordinates the team **without requiring constant input**

### 👔 HR
The agent architect who:
- Creates 3 candidate variants for each role
- Conducts interviews
- Installs winning candidates
- Sources agents from external repositories

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│  1. /start → Tech Lead asks brief questions                │
│                     ↓                                        │
│  2. Tech Lead identifies roles needed (autonomous)         │
│                     ↓                                        │
│  3. HR creates 3 candidates per role                        │
│                     ↓                                        │
│  4. You choose winners → Agents installed                   │
│                     ↓                                        │
│  5. Team works → Recruits more agents as needed            │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

```
.github/
├── agents/                    # Active agents
│   ├── tech-lead.agent.md     # Autonomous project leader
│   ├── hr.agent.md            # Agent architect
│   └── candidates/            # Temporary candidates
├── prompts/                   # Available prompts
│   ├── start.prompt.md
│   ├── recruit.prompt.md
│   └── team.prompt.md
├── instructions/              # Coding standards
│   └── github-best-practices.instructions.md
├── skills/                    # Bundled capabilities
│   └── agent-template/
└── copilot-instructions.md    # Main instructions
```

## External Resources

The factory sources agents and skills from:
- **[GitHub Awesome Copilot](https://github.com/github/awesome-copilot)** - Community agents and prompts
- **[Anthropic Skills](https://github.com/anthropics/skills)** - Specialized skills

## Key Principle: Trust the Autonomy

The Tech Lead is designed to work **without constant user input**. After the initial interview:

1. ✅ Tech Lead proceeds autonomously
2. ✅ HR creates candidates without asking
3. ✅ You're only interrupted for candidate selection
4. ✅ Work continues without waiting for approval

**Only interrupt when truly necessary!**

## Customization

### Adding More Instructions
Create files in `.github/instructions/` with the pattern `*.instructions.md`:
```yaml
---
description: 'Your instruction description'
applyTo: '**/*.ts'  # File pattern
---
# Your instructions here
```

### Adding Skills
Create folders in `.github/skills/` with a `SKILL.md` file:
```yaml
---
name: 'skill-name'
description: 'What the skill does'
---
# Skill instructions
```

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Follow the GitHub best practices in this repo
4. Submit a pull request

## Credits

Adapted from [fltman/agent-factory](https://github.com/fltman/agent-factory) for GitHub Copilot.

## License

MIT License - see [LICENSE](LICENSE) for details.
