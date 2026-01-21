---
agent: 'agent'
description: 'View current agent team and their roles'
model: 'gpt-4o-mini'
---

# 👥 Team Overview

Display an overview of all agents in the project.

## Instructions

1. **List all agents** in `.github/agents/`:
   ```bash
   ls -la .github/agents/*.agent.md 2>/dev/null | grep -v candidates
   ```

2. **For each agent, extract**:
   - Name (from `name:` in frontmatter)
   - Role/Description (from `description:`)
   - Tools (from `tools:`)
   - Model (from `model:`)

3. **Present in table format**:
   ```
   ┌────────────────────────────────────────────────────────────┐
   │                    🏢 PROJECT TEAM                         │
   ├────────────────────────────────────────────────────────────┤
   │ AGENT          │ ROLE              │ TOOLS      │ MODEL    │
   ├────────────────────────────────────────────────────────────┤
   │ tech-lead      │ Project Leader    │ fs,term,gh │ gpt-4o   │
   │ hr             │ Agent Architect   │ fs,term,gh │ gpt-4o   │
   │ [more...]      │                   │            │          │
   └────────────────────────────────────────────────────────────┘
   ```

4. **Also display**:
   - Total number of agents
   - Any candidates currently under recruitment
   - Most recently recruited agent

## If No Agents Exist

```
⚠️ The team is empty!

Run /recruit or talk to Tech Lead to start building your team.
```

## Team Dynamics

If the user wants, also analyze:
- What competencies exist
- Any gaps in the team
- Suggestions for next recruitment

## External Resources

Show available agents from:
- **GitHub Awesome Copilot**: https://github.com/github/awesome-copilot/blob/main/docs/README.agents.md
- **Anthropic Skills**: https://github.com/anthropics/skills

These can be recruited to extend your team!
