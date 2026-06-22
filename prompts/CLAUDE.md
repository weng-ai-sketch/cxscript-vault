# Comprehensive Guide to Claude Code (2026)
*Updated June 2026 | Based on official Anthropic documentation*

---

## What Is Claude Code?

Claude Code is an AI-powered agentic coding assistant that reads your codebase, edits files, runs commands, and integrates directly with your development tools — without copy-pasting between windows. It's available in your terminal, IDE, desktop app, browser, and even Slack.

Unlike typical AI chat tools, Claude Code lives *inside* your development environment and takes real actions: it reads files, runs tests, commits to git, opens pull requests, and coordinates multi-agent workflows.

---

## Where to Access Claude Code

| Surface | Best For |
|---|---|
| **Terminal CLI** | Full-featured, composable, CI/CD-friendly |
| **VS Code / Cursor** | Inline diffs, @-mentions, conversation history |
| **JetBrains (IntelliJ, PyCharm, WebStorm)** | Interactive diff viewing, selection context |
| **Desktop App** | Visual diff review, parallel sessions, scheduled tasks |
| **Web (claude.ai/code)** | No local setup, work on repos you don't have locally |
| **iOS App** | Remote task kickoff, check in from anywhere |
| **Slack** | Mention `@Claude` with a bug report, get a PR back |

> Most surfaces require a Claude subscription or Anthropic Console account.

---

## Installation (Terminal CLI)

### macOS / Linux / WSL
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows PowerShell
```powershell
irm https://claude.ai/install.ps1 | iex
```

### Windows CMD
```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

### Homebrew (macOS)
```bash
brew install --cask claude-code
# For latest version:
brew install --cask claude-code@latest
```

> **Note:** Native install auto-updates. Homebrew and WinGet do not — run `brew upgrade claude-code` or `winget upgrade Anthropic.ClaudeCode` manually.

### Start Claude Code in any project
```bash
cd your-project
claude
```
You'll be prompted to log in on first use.

---

## Which Model Should You Use?

| Model | Best For | Cost |
|---|---|---|
| **Claude Sonnet 4.6** *(daily driver)* | 90%+ of coding tasks; preferred by 70% of developers | $3/$15 per 1M tokens |
| **Claude Opus 4.8** | Complex architecture, deep reasoning, extended autonomous sessions | $5/$25 per 1M tokens |
| **Claude Haiku 4.5** | Fast, lightweight tasks | Lowest cost |

**Context window:** Sonnet 4.6 and Opus 4.8 both support 1 million tokens (~555,000–750,000 words of code).

**Effort levels** (set via `CLAUDE_CODE_EFFORT_LEVEL`):
- `low` → fast, less thorough
- `medium` → balanced
- `high` → default on Sonnet 4.6 and Opus 4.6
- `xhigh` → Opus 4.7 and 4.8 only
- `max` → deepest reasoning available

> Add the word **"ultrathink"** in any prompt to activate deep reasoning mode.

---

## Core Capabilities

### 1. Build Features & Fix Bugs
Describe what you want in plain language. Claude Code plans the approach, writes code across multiple files, and verifies it works.

```bash
claude "add a dark mode toggle to the settings page"
claude "fix the login error that appears when the session expires"
```

For bugs, paste an error message. Claude traces it through your codebase, finds the root cause, and implements a fix.

### 2. Automate Tedious Work
```bash
claude "write tests for the auth module, run them, and fix any failures"
claude "fix all lint errors in the project"
claude "update all deprecated dependencies"
claude "write release notes from the last 10 commits"
```

### 3. Git & Pull Requests
Claude Code works directly with git — stages changes, writes commit messages, creates branches, opens PRs.
```bash
claude "commit my changes with a descriptive message"
claude "open a PR for the feature I just built"
```

### 4. Pipe, Script & Automate (CLI)
Claude Code follows Unix philosophy — it's composable and scriptable:
```bash
# Analyze logs
tail -200 app.log | claude -p "Slack me if you see any anomalies"

# Automate translations in CI
claude -p "translate new strings into French and raise a PR for review"

# Security review on changed files
git diff main --name-only | claude -p "review these files for security issues"
```

---

## Key Features to Know

### CLAUDE.md — Give Claude Persistent Instructions
A `CLAUDE.md` file in your project root is read at the start of every session. Use it for:
- Coding standards and style rules
- Architecture decisions
- Preferred libraries and tools
- Review checklists and deployment steps

Claude also builds **Auto Memory** as it works — saving learnings like build commands and debugging insights across sessions automatically, without you writing anything.

### Plan Mode
Before Claude touches any code, it can create a detailed plan for you to review and approve. Great for complex tasks.

Activate: type `/plan` or set permission mode to `plan`.

### Skills — Package Repeatable Workflows
Create custom slash commands your team can share:
- `/review-pr` → runs your standard PR review checklist
- `/deploy-staging` → triggers your staging deployment flow
- `/security-check` → runs a security audit

### Hooks — Automate Around Claude's Actions
Run shell commands before or after Claude Code actions:
- Auto-format files after every edit
- Run lint checks before commits
- Notify a channel when a task completes

### Scheduled Tasks / Routines
Automate recurring work:
- Morning PR reviews
- Overnight CI failure analysis
- Weekly dependency audits
- Sync docs after PRs merge

**Routines** run on Anthropic's infrastructure (keep running even when your computer is off).
**Desktop Scheduled Tasks** run on your machine.

```bash
/schedule  # create a routine
/loop 5m check if the deployment finished  # repeating poll
```

### Sub-Agents (Multi-Agent Mode)
Spawn multiple Claude Code agents working in parallel on different parts of a task simultaneously. A lead agent coordinates, assigns subtasks, and merges results. Real production results: teams report 50–100% speed gains on large codebases.

### MCP — Connect to External Tools
Model Context Protocol (MCP) connects Claude Code to external services:
- Google Drive (read design docs)
- Jira (update tickets)
- Slack (pull data, post updates)
- GitHub / GitLab
- Your own custom tooling

---

## Context Window Management

Claude doesn't load your entire codebase immediately — it reads relevant files and keeps context as you iterate.

**Watch your context usage:**
| Context Level | What to Do |
|---|---|
| 0–50% | Work freely |
| 50–70% | Stay aware |
| 70–90% | Run `/compact` to compress |
| 90%+ | Run `/clear` — mandatory |

> Warning: At 85%+ context, hallucinations increase and responses become erratic. Don't ignore the signals.

---

## Prompting Tips for Best Results

**Be explicit, not implicit.** State what you want even when it seems obvious.

✅ "Examine the existing documentation before writing any code"
✅ "Use React 18 specifically, not Next.js"
✅ "Do not modify any existing files in /api"
✅ "Create files using this folder structure: /src/features/[name]/index.ts"

❌ "Build a login feature" (too vague)

**The test:** If a competent developer read your prompt with zero context, could they build exactly what you have in mind? If not, add more detail.

**Useful prompt patterns:**
- For features: `"Build [X] using [Y library]. It should [behavior]. Do not change [Z]."`
- For bugs: `"Fix this error: [paste error]. The issue appears in [module]."`
- For reviews: `"Review [file/PR] and flag any security issues or logic errors."`
- For refactoring: `"Refactor [module] to follow [pattern]. Keep existing tests passing."`

---

## Safety & Permissions

Claude Code has a layered permission system:

| Permission Mode | What Claude Can Do |
|---|---|
| `default` | Ask before risky actions |
| `acceptEdits` | Auto-accept file edits |
| `plan` | Plan only, no code changes |
| `auto` | Full autonomy within sandbox |
| `dontAsk` | Skip confirmations |
| `bypassPermissions` | Maximum access (use carefully) |

**Write access:** By default, Claude Code can only write to the folder where it was started and its subfolders.

**Sandboxing:** Enable `/sandbox` to define boundaries where Claude can work autonomously with filesystem and network isolation.

> Important: Claude Code can generate ~1.75x more logic errors than human-written code (ACM 2025). Always verify outputs, especially in production contexts.

---

## Common Slash Commands

| Command | What It Does |
|---|---|
| `/plan` | Switch to planning mode |
| `/compact` | Compress context when getting full |
| `/clear` | Reset context completely |
| `/sandbox` | Enable sandboxed execution |
| `/schedule` | Create a routine or scheduled task |
| `/loop [interval]` | Repeat a prompt on a schedule within session |
| `/effort` | Change reasoning effort level |
| `/desktop` | Hand off to Desktop app for visual diff |
| `/security-audit` | Run 6-phase security audit |

---

## CI/CD Integration

Claude Code works headlessly in CI pipelines with the `-p` (print/non-interactive) flag:

```bash
# In GitHub Actions or GitLab CI:
claude -p "review changed files and comment on any issues"
claude -p "run tests and create a summary report"
```

Also supports native GitHub Actions and GitLab CI/CD integrations for automated code review and issue triage.

---

## Remote Work & Cross-Device Continuity

Sessions aren't tied to one surface:
- **Remote Control:** Continue a session from your phone or any browser
- **Teleport:** Kick off a long task on web/iOS, pull it into your terminal with `claude --teleport`
- **Dispatch:** Message from your phone, open the Desktop session it creates
- **Desktop handoff:** From terminal, type `/desktop` to move to visual diff review

---

## Resources & Learning

| Resource | Link |
|---|---|
| Official Docs | code.claude.com/docs |
| Anthropic Free Course | anthropic.skilljar.com/claude-code-101 |
| Community Hub (ClaudeLog) | claudelog.com |
| Prompt Engineering Guide | docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview |
| MCP Quickstart | code.claude.com/docs/en/mcp-quickstart |
| CLI Reference | code.claude.com/docs/en/cli-reference |

---

## Quick Reference Cheat Sheet

```
Install:       curl -fsSL https://claude.ai/install.sh | bash
Start:         cd your-project && claude
Plan first:    /plan
Compress:      /compact
Full reset:    /clear
Headless/CI:   claude -p "your task here"
Schedule:      /schedule
Pipe logs:     tail -200 app.log | claude -p "check for anomalies"
Deep think:    add "ultrathink" to any prompt
```

---

*Last updated: June 2026 | Sources: Anthropic official documentation, code.claude.com*
