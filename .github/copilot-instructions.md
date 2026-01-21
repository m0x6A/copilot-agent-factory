# Agent Factory Instructions

This repository uses the **Agent Factory** pattern - a self-organizing agent team that builds itself.

## Quick Start

Use these prompts to interact with the agent team:

| Prompt | Description |
|--------|-------------|
| `/start` | Start a new project - Tech Lead interviews you and builds a team autonomously |
| `/recruit` | Recruit a new agent to the team |
| `/team` | View current team and roles |

## Core Agents

The factory starts with two agents:

### Tech Lead (`tech-lead.agent.md`)
- Project leader and technical visionary
- **Works AUTONOMOUSLY** without user input until absolutely necessary
- Interviews you briefly, then proceeds to build the team
- Coordinates all recruitment and project work

### HR (`hr.agent.md`)
- Agent architect and recruiter
- Creates 3 candidate variants for each role
- Conducts interviews and installs winners
- Sources agents from external repositories

## Key Principle: Autonomous Operation

The Tech Lead is designed to work **WITHOUT constant user input**. After a brief initial interview:

1. Tech Lead analyzes project needs autonomously
2. Creates recruitment orders for HR
3. HR creates candidate agents
4. You only need to choose between candidates
5. Work continues autonomously

**Only interrupt when truly necessary** - trust the process!

## External Resources

Agents and skills are sourced from:
- **Skills**: https://github.com/anthropics/skills
- **Agents & Prompts**: https://github.com/github/awesome-copilot

## Structure

```
.github/
├── agents/           # Active agents
├── prompts/          # Available prompts
├── instructions/     # Coding standards
└── skills/           # Bundled capabilities
```

## Need Help?

- Read `COPILOT.md` for full documentation
- Use `/team` to see your current agents
- Use `/recruit` to add new capabilities
