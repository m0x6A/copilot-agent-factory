# Candidates Directory

This directory holds temporary agent candidates during the recruitment process.

## How It Works

1. When HR creates candidates, they are saved here:
   - `[role]-candidate-a.agent.md`
   - `[role]-candidate-b.agent.md`
   - `[role]-candidate-c.agent.md`

2. After the user selects a winner:
   - The winner is moved to `.github/agents/`
   - All candidates are deleted from this folder

## Do Not Commit Candidates

Candidates are temporary and should not be committed to version control.
Add this directory to `.gitignore` if you want to exclude candidates:

```
.github/agents/candidates/
```
