# Agent Setup

## Overview

CPCRM uses GitHub Copilot with Claude as a partner agent for AI-powered development. Custom agents in `.github/agents/` provide domain-specific context for different types of work.

## Available agents

### General purpose

| Agent | File | Use for |
|-------|------|---------|
| code-reviewer | `code-reviewer.agent.md` | PR code reviews — TypeScript, React, Descope, security |
| security-reviewer | `security-reviewer.agent.md` | Security audits — auth flows, Azure config, vulnerabilities |
| test-writer | `test-writer.agent.md` | Writing Jest + React Testing Library tests |
| devops-engineer | `devops-engineer.agent.md` | Azure Bicep, infrastructure, deployment |
| doc-updater | `doc-updater.agent.md` | Keeping README and docs in sync with code |
| full-app-debugger | `full-app-debugger.agent.md` | Diagnosing build errors, DB issues, cross-stack problems |

### Project-specific

| Agent | File | Use for |
|-------|------|---------|
| metadata-engine | `metadata-engine.agent.md` | Dynamic object engine backend — APIs, JSONB queries, validation |
| admin-ui-builder | `admin-ui-builder.agent.md` | Admin UI, field/layout builders, dynamic record pages |
| migration-specialist | `migration-specialist.agent.md` | PostgreSQL migrations on Azure Flexible Server |

### Existing (created before agent setup)

| Agent | File | Use for |
|-------|------|---------|
| expert-react-frontend-engineer | `expert-react-frontend-engineer.agent.md` | React frontend work |
| bicep-code-best-practices | `bicep-code-best-practices.instructions.md` | Bicep coding standards (instructions file, not an agent) |

## How to use agents

### From the Agents tab (github.com)

1. Go to your repo → **Agents** tab
2. Click in the prompt box
3. Select an agent from the dropdown (e.g. Claude)
4. Type your request, mentioning the custom agent if needed:
   "Use @metadata-engine to implement the field validation service"
5. Submit — the agent starts a session and works asynchronously

### From issues

1. Create an issue with a clear description
2. In the **Assignees** dropdown, select **Claude**
3. Claude picks up the issue, creates a branch, and opens a draft PR

### From PR comments

Comment on any PR with:
- `@claude fix the failing tests`
- `@claude review this for security issues`

### From VS Code

1. Open Copilot Chat
2. Select an agent from the agents dropdown
3. Chat normally — the agent has your workspace context

## Automated workflows

These run without human intervention via GitHub Actions:

| Workflow | Trigger | What it does |
|----------|---------|-------------|
| Claude Lint Fix | Lint fails on a PR | Auto-fixes ESLint/Prettier issues |
| Claude Nightly Docs | 2 AM UTC daily | Updates docs based on recent commits |
| DB Connection Gate | PR to main | Checks build + PostgreSQL connectivity |

The lint fix and nightly docs workflows need an `ANTHROPIC_API_KEY` secret.
The DB connection gate needs `PGHOST`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` secrets.

## Which agent for which task?

| Task type | Agent |
|-----------|-------|
| Database migration | @migration-specialist |
| Object engine API work | @metadata-engine |
| Admin UI or dynamic pages | @admin-ui-builder |
| General React frontend | @expert-react-frontend-engineer |
| Azure Bicep / infra | @devops-engineer |
| Writing tests | @test-writer |
| PR code review | @code-reviewer |
| Security audit | @security-reviewer |
| Build broken / DB failing | @full-app-debugger |
| Docs out of date | @doc-updater |
