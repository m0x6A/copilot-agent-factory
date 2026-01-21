---
agent: 'agent'
description: 'Start a new project - Tech Lead interviews you about what should be built and then works AUTONOMOUSLY to build the team'
model: 'GPT-5 mini'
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
      After getting initial answers, PROCEED AUTONOMOUSLY to recruit the core team.
      IMPORTANT: The Tech Lead MUST NOT begin implementation work (coding features, running scaffolding that creates production code, or integrating systems) until the core team roles are recruited and at least one representative for each required role is accepted by the user.
      Allowed pre-team actions: writing recruitment orders, producing design docs, and creating repository/task scaffolding (e.g., issue templates, TODOs). Any code that implements features or services requires an assembled team.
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

Additional rules for the Tech Lead & HR:
- **Manage progress:** Tech Lead must update the shared TODO list (`manage_todo_list`) at each major step (discovery complete, recruitment orders created, candidates presented, team assembled, implementation started).
- **User choices required:** HR must pause and present candidate options; the user must explicitly select winners before the Tech Lead proceeds to implementation.
- **Violation handling:** If the Tech Lead begins implementation before team assembly, HR should be notified and recruitment restarted.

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
