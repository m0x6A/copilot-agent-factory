---
agent: 'agent'
description: 'Start a new project - Tech Lead interviews you about what should be built and then works AUTONOMOUSLY to build the team'
model: 'claude-sonnet-4'
---

# 🚀 Project Start

Time to start a new project! The Tech Lead will now interview you to understand what should be built and which agents are needed.

## Instructions

1. **Activate the Tech Lead agent** with the following prompt:

   ```
   Use the Tech Lead agent to start a new project.
   
   Tech Lead should:
   1. Interview the user about the project (discovery phase) - BRIEFLY
   2. Analyze which agents/roles are needed
   3. Create recruitment orders for HR
   4. Coordinate team building AUTONOMOUSLY
   
   Begin with the discovery interview. Keep it brief - only ask essential questions.
   After getting initial answers, PROCEED AUTONOMOUSLY without waiting for user input.
   ```

2. **Tech Lead conducts brief discovery** - asks about:
   - What should be built?
   - Tech stack preferences?
   - First milestone?

3. **Tech Lead identifies roles** based on answers

4. **Recruitment loop starts AUTONOMOUSLY**:
   - Tech Lead sends order to HR
   - HR creates candidates
   - Interview is conducted
   - User chooses
   - Repeat until team is complete

## Expected Output

After /start you should have:
- A clear project description
- An initial team of agents
- A plan for the first milestone

## Key Principle: Autonomous Operation

The Tech Lead is designed to work **WITHOUT constant user input**. After the initial brief interview:

- Tech Lead will analyze needs autonomously
- Create recruitment orders without asking permission
- Coordinate with HR to build the team
- Only interrupt you for:
  - Choosing between candidates (user decision required)
  - Truly ambiguous requirements
  - Scope-changing decisions

**Trust the process** - let the Tech Lead drive the project forward.

## Tips

- Be as specific as possible with Tech Lead during the initial interview
- You can always recruit more agents later with /recruit
- Use /team to see your current team
- If something is unclear, the Tech Lead will ask - otherwise they'll proceed
