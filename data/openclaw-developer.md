# OpenClaw for Developers

## Overview

OpenClaw is, at its core, a developer's tool. It's an open-source agent runtime that connects LLMs to real system tools — file I/O, shell execution, git, browsers, APIs, and messaging channels. For developers, it bridges the gap between "AI that chats" and "AI that ships."

---

## Architecture (What You're Actually Working With)

OpenClaw runs a **WebSocket Gateway** on your machine that:
- Accepts messages from connected channels (Telegram, Discord, WhatsApp, CLI)
- Runs agent turns (model + tools)
- Routes results back to the appropriate channel

```
[Telegram/Discord/CLI] → [Gateway] → [Model + Tools] → [Response]
                                          ↓
                              [Files, Shell, Git, Browser, APIs]
```

---

## Core Developer Use Cases

### 1. Coding Agent (Build Features Autonomously)
- Delegate full coding tasks to sub-agents (Codex, Claude Code, OpenCode, Pi).
- Example: "Build a REST API for user auth with JWT" → OpenClaw spawns a coding agent, it writes the code, runs tests, and commits — you get a Telegram message when it's done.
- Run multiple agents in parallel using git worktrees for simultaneous feature development.
- Trigger coding tasks remotely from your phone via Telegram.

### 2. GitHub Automation
- Monitor PRs, issues, and CI runs via the `github` skill (`gh` CLI).
- Auto-assign issues to coding agents for fixing.
- Review PRs: spawn a Codex agent in a temp dir, get a review summary delivered to Telegram.
- Batch PR reviews: deploy an army of Codex agents, one per PR, running in parallel.
- Post review comments, approve PRs, and merge — all via chat.

### 3. DevOps & Shell Automation
- Execute shell commands, run scripts, manage services — all via natural language.
- Monitor server health, restart services, tail logs.
- Set up cron jobs for automated builds, deploys, or health checks.
- SSH into remote machines and run operations (via TOOLS.md config).

### 4. MCP Server Integration
- Connect any MCP (Model Context Protocol) server via `mcporter`.
- Access Zapier (5000+ apps), Notion, Linear, GitHub, and custom APIs through a unified interface.
- Call MCP tools directly: `mcporter call zapier.google_sheets_create_spreadsheet`

### 5. Local File & Code Operations
- Read, write, and edit files directly on your machine.
- Search codebases, refactor modules, update documentation.
- Apply patches, resolve merge conflicts, generate boilerplate.

### 6. Sub-Agent Orchestration
- Spawn isolated sub-agents for parallel workstreams.
- Monitor agent progress, steer agents mid-task, or kill runaway processes.
- Use `sessions_spawn` for ACP harness agents (Claude Code, Codex) in thread-bound sessions.

### 7. Browser Automation
- Three browser modes: standard, CDP, and Peekaboo (macOS UI automation).
- Scrape web pages, fill forms, take screenshots, interact with web UIs.
- Automate repetitive browser-based workflows.

### 8. API Development & Testing
- Test endpoints, inspect responses, and iterate on APIs conversationally.
- Connect to external APIs via direct HTTP or MCP tools.
- Generate OpenAPI specs and client code from existing endpoints.

### 9. Database & Data Operations
- Read/write to Google Sheets as a lightweight database (via `gog` skill).
- Execute queries, transform data, and generate reports.
- Pipe data between tools (API → transform → Sheets → notify).

### 10. Skill Development
- Build custom skills (SKILL.md + scripts) for any repeated workflow.
- Publish skills to ClawhHub marketplace for the community.
- Skills are just Markdown + shell scripts — no framework lock-in.

---

## Developer Workflow Example

```
# Scenario: Fix a GitHub bug report, end-to-end

1. OpenClaw detects new issue via heartbeat (GitHub skill)
2. Reads issue, understands the bug
3. Creates a git worktree: /tmp/fix-issue-42
4. Spawns Codex agent with the bug description
5. Codex finds root cause, writes fix, adds test
6. OpenClaw reviews diff, runs tests
7. Creates PR with description and links issue
8. Notifies you on Telegram: "PR #43 ready for review ✅"
```

---

## Key Tools & Skills for Developers

| Tool/Skill | What It Enables |
|------------|----------------|
| `coding-agent` | Codex, Claude Code, OpenCode, Pi — autonomous coding |
| `github` skill | PRs, issues, CI, code review via `gh` CLI |
| `gh-issues` skill | Automated issue → fix → PR pipeline |
| `mcporter` | MCP server connections (Zapier, Linear, Notion, etc.) |
| `exec` tool | Shell command execution |
| `read/write/edit` | Direct file system operations |
| `peekaboo` | macOS UI automation and screenshots |
| `oracle` | LLM prompt + file bundling for complex analysis |
| `web_fetch` | Scrape docs, inspect APIs |
| Cron Jobs | Scheduled builds, deploys, health checks |

---

## Tool Groups (Built-in)

| Group | Tools |
|-------|-------|
| `group:runtime` | exec, bash, process |
| `group:fs` | read, write, edit, apply_patch |
| `group:sessions` | sessions_list, sessions_history, sessions_send, sessions_spawn |
| `group:memory` | memory_search, memory_get |
| `group:web` | web_search, web_fetch |

---

## Why OpenClaw for Developers

- **Local-first** — runs on your machine, full control over data and execution
- **Real tool access** — not sandboxed demos; actual shell, files, git, browser
- **Async by default** — kick off a coding task, come back when it's done
- **Channel-native** — trigger work from Telegram while away from your desk
- **Extensible** — skills system means any tool can become an agent capability
- **Open source** — fork it, extend it, run it on a Pi, VPS, or Mac mini

---

## Advanced Patterns

### Parallel Development Army
```bash
# Create worktrees for 3 features
git worktree add -b feature/auth /tmp/feat-auth main
git worktree add -b feature/api /tmp/feat-api main
git worktree add -b feature/ui /tmp/feat-ui main

# Spawn Codex in each — all run in parallel
# OpenClaw monitors and notifies when each is done
```

### Remote Development
- OpenClaw on a Mac mini at home
- You're on your phone → Telegram message: "Add dark mode to the dashboard"
- Codex runs, commits, opens PR — you review from your phone

### Agent-Owned Automation
- OpenClaw runs as a background service (LaunchAgent on macOS)
- Heartbeat every 10-30 minutes checks for new issues, failing tests, PR comments
- Responds autonomously to routine tasks, escalates edge cases to you

---

## Getting Started for Developers

1. Install OpenClaw: `npm install -g openclaw`
2. Run setup: `openclaw setup`
3. Connect Telegram: `openclaw channels login --channel telegram`
4. Install coding-agent skill: `openclaw skills install coding-agent`
5. Install github skill: `openclaw skills install github`
6. Set up MCP tools: `mcporter config add <server>`
7. Configure HEARTBEAT.md with your dev workflow checks
8. Start building 🚀
