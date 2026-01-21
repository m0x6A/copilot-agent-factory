---
description: 'GitHub best practices for code, commits, PRs, and project structure. Apply to all files in the repository.'
applyTo: '**'
---

# GitHub Best Practices

These instructions apply to all work in this repository to ensure GitHub best practices are followed.

## Code Quality

### General Principles
- Write clean, readable, and maintainable code
- Follow the principle of least surprise
- Prefer explicit over implicit
- Keep functions small and focused
- Use meaningful variable and function names

### Documentation
- Include README.md with clear setup instructions
- Document public APIs and complex logic
- Use JSDoc, docstrings, or equivalent for your language
- Keep documentation close to the code it describes

## Git Commit Practices

### Commit Messages
Follow the Conventional Commits specification:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add OAuth2 login support
fix(api): handle null response from external service
docs(readme): update installation instructions
```

### Commit Best Practices
- Make atomic commits (one logical change per commit)
- Write commits in imperative mood ("Add feature" not "Added feature")
- Keep subject line under 50 characters
- Wrap body at 72 characters
- Reference issues when applicable (`Fixes #123`)

## Branch Strategy

### Branch Naming
Use descriptive branch names:
- `feature/add-user-authentication`
- `fix/login-redirect-loop`
- `docs/update-api-reference`
- `refactor/simplify-data-layer`

### Branch Workflow
1. Create feature branches from `main`
2. Keep branches short-lived
3. Rebase or merge `main` regularly to stay current
4. Delete branches after merging

## Pull Requests

### PR Guidelines
- Keep PRs focused and reasonably sized
- Include a clear description of changes
- Reference related issues
- Add screenshots for UI changes
- Request reviews from appropriate team members

### PR Template Elements
- **What**: Brief description of changes
- **Why**: Motivation and context
- **How**: Technical approach taken
- **Testing**: How changes were verified
- **Screenshots**: If applicable

### Review Best Practices
- Be constructive and respectful
- Focus on the code, not the author
- Suggest improvements, don't just criticize
- Approve when ready, request changes when needed

## Repository Structure

### Standard Files
Every repository should have:
- `README.md` - Project overview and setup
- `LICENSE` - License information
- `.gitignore` - Files to exclude from version control
- `CONTRIBUTING.md` - Contribution guidelines (for open source)
- `CODE_OF_CONDUCT.md` - Community standards (for open source)

### GitHub-Specific Directories
- `.github/` - GitHub configuration
  - `workflows/` - GitHub Actions
  - `ISSUE_TEMPLATE/` - Issue templates
  - `PULL_REQUEST_TEMPLATE.md` - PR template
  - `agents/` - Copilot agents
  - `prompts/` - Copilot prompts
  - `instructions/` - Copilot instructions

## Security

### Secrets Management
- Never commit secrets, API keys, or credentials
- Use environment variables for configuration
- Use GitHub Secrets for CI/CD
- Add sensitive files to `.gitignore`

### Dependency Security
- Keep dependencies up to date
- Enable Dependabot alerts
- Review security advisories regularly
- Pin dependency versions in production

## GitHub Actions

### Workflow Best Practices
- Use specific action versions (not `@latest`)
- Minimize permissions with `permissions:` block
- Cache dependencies when possible
- Use matrix builds for multi-platform testing
- Add status badges to README

### Example Workflow Structure
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup
        # ...
      - name: Test
        # ...
```

## Issue Management

### Issue Best Practices
- Use descriptive titles
- Include reproduction steps for bugs
- Add labels for categorization
- Link related issues and PRs
- Close issues when resolved

### Issue Templates
Create templates for:
- Bug reports
- Feature requests
- Documentation improvements
