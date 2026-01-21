# Agent Factory 🏭

> A self-organizing agent team that builds itself — adapted for GitHub Copilot.

## Concept

This project uses a meta-approach to agents: **Agents that recruit agents**.

Instead of manually creating agents, you start with two core agents (Tech Lead + HR) who then build your team based on project needs.

## How It Works

```
┌─────────────────────────────────────────────────────────────┐
│  1. PROJECT START                                           │
│     /start → Tech Lead interviews you about the project    │
│                                                             │
│  2. TEAM ANALYSIS                                           │
│     Tech Lead identifies what roles are needed              │
│                                                             │
│  3. RECRUITMENT                                             │
│     Tech Lead → Recruitment Order → HR                      │
│     HR creates 3 candidate variants                         │
│                                                             │
│  4. INTERVIEW                                               │
│     Tech Lead + HR interview candidates                     │
│     You choose the winner                                   │
│                                                             │
│  5. EXPANSION                                               │
│     All agents can request new colleagues via HR            │
│     Team grows organically based on needs                   │
└─────────────────────────────────────────────────────────────┘
```

## Prompts

| Prompt | Description |
|--------|-------------|
| `/start` | Start new project - Tech Lead interviews you |
| `/recruit` | Recruit a new agent to the team |
| `/team` | View current team and roles |

## Core Agents

### 🎯 Tech Lead
- **Role**: Project leader and technical visionary
- **Responsibility**: Understand the project, identify needs, delegate **autonomously**
- **Trigger**: Project start, strategic decisions
- **Autonomy**: Works independently without user input until absolutely necessary

### 👔 HR  
- **Role**: Agent architect and recruiter
- **Responsibility**: Design agents, create candidates, conduct interviews
- **Trigger**: When anyone needs a new colleague

## Recruitment Process

1. **Order**: Tech Lead (or any agent) sends recruitment order to HR
2. **Design**: HR creates 3 candidate variants:
   - 🅰️ **Specialist** - Narrow and deep
   - 🅱️ **Generalist** - Broad and flexible  
   - 🅲 **Innovator** - Unexpected approach
3. **Interview**: Candidates are tested with scenario questions
4. **Choice**: You choose the winner
5. **Installation**: Winner is saved in `.github/agents/`

## Project Structure

```
.github/
├── agents/
│   ├── tech-lead.agent.md      # Project leader (autonomous)
│   ├── hr.agent.md             # Agent architect
│   ├── candidates/             # Temporary candidates during recruitment
│   └── [dynamic agents...]
├── prompts/
│   ├── start.prompt.md         # Project start
│   ├── recruit.prompt.md       # Recruitment process
│   └── team.prompt.md          # Team overview
├── instructions/
│   └── github-best-practices.instructions.md
├── skills/
│   └── agent-template/
│       └── SKILL.md            # Template for creating agents
└── copilot-instructions.md
```

## Quick Start

```bash
# 1. Start the project
/start

# 2. Answer Tech Lead's questions about what you want to build

# 3. Tech Lead identifies roles and starts recruitment AUTONOMOUSLY

# 4. Participate in interviews and choose your agents

# 5. Start building with your new team!
```

## Tips

- **Be specific** with Tech Lead about what you want to build
- **Think in roles** - what competencies are needed?
- **Iterate** - you can always recruit more agents later
- **Everyone can recruit** - agents can ask HR for colleagues
- **Trust the autonomy** - Tech Lead works independently, only interrupting when truly necessary

## Design Principles

1. **Progressive Team Building** - Start small, grow as needed
2. **Human in the Loop** - You approve all recruitments
3. **Specialization** - Each agent has a clear focus
4. **Self-organization** - Agents can identify their own needs and recruit colleagues
5. **Autonomous Operation** - Tech Lead operates without user intervention until necessary

## 🔄 Self-Organizing Team

**All agents can request new colleagues via HR!**

This is the core of Agent Factory. When an agent is working and realizes it needs help:

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend-dev: "I need help with API integration..."        │
│         │                                                    │
│         ▼                                                    │
│  Frontend-dev → Recruitment Order → HR                      │
│         │                                                    │
│         ▼                                                    │
│  HR creates 3 candidates for "API Specialist"               │
│         │                                                    │
│         ▼                                                    │
│  Frontend-dev + Tech Lead interview → User chooses          │
│         │                                                    │
│         ▼                                                    │
│  New colleague: api-specialist.agent.md installed           │
└─────────────────────────────────────────────────────────────┘
```

Recruitment order format (all agents have this in their prompt):
```
RECRUITMENT ORDER
=================
Role: [title]
Purpose: [why this role is needed]
Core Competencies: [what the agent must know]
Tools: [what MCP servers/tools the agent needs]
Collaborates With: [other agents]
Priority: [high/medium/low]
```

## External Resources

Skills and agents are sourced from:
- **Skills**: https://github.com/anthropics/skills
- **Agents & Prompts**: https://github.com/github/awesome-copilot

## Technical Notes

- Agents are loaded by GitHub Copilot from `.github/agents/`
- Prompts are available via `/prompt-name` in Copilot Chat
- Instructions apply automatically based on file patterns
- Skills provide bundled resources for specialized tasks
- Use `*.agent.md` format for agents, `*.prompt.md` for prompts
- Follow GitHub Copilot frontmatter conventions
