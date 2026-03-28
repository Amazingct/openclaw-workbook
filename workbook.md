# OpenClaw Workbook

---

## Chapter 0: Recap & CurateLearn Platform

### Recap of Day 1 and Day 2

*(Recap content from previous sessions)*

### CurateLearn Platform

- **The Class Organization Space** — where sessions, modules, and materials are structured
- **Library** — access to resources, reference materials, and recordings
- **Certificate Generation** — automated certificates upon completion
- **Mobile App** — access the platform on the go
- **Other Features** — collaboration tools, progress tracking, and more

---

## Chapter 1: Getting Started with OpenClaw

### What is OpenClaw?

OpenClaw is an open-source, persistent AI agent runtime that runs locally on your machine. It connects large language models (LLMs) to real system tools — file I/O, shell execution, git, browsers, APIs, and messaging channels. Unlike typical AI chatbots, OpenClaw doesn't just talk — it *acts*.

It runs a **WebSocket Gateway** on your machine that:
- Accepts messages from connected channels (Telegram, Discord, WhatsApp, CLI)
- Runs agent turns (model + tools)
- Routes results back to the appropriate channel

```
[Telegram/Discord/CLI] → [Gateway] → [Model + Tools] → [Response]
                                          ↓
                              [Files, Shell, Git, Browser, APIs]
```

### Why OpenClaw (OpenClaw vs ChatGPT)

| | OpenClaw | ChatGPT |
|---|---------|---------|
| **Grows with you** | Remembers things and gets better over time via local memory | Resets per conversation (unless using memory, which is limited) |
| **Highly personalised** | Your tone, workflow, and preferences baked into `SOUL.md` | Generic personality with limited customization |
| **Conversation history** | Hosted locally on your machine — you own it | Stored on OpenAI's servers |
| **Local models** | Can connect to local models (Ollama, LM Studio, etc.) | Locked to OpenAI models |
| **Tool access** | Real shell, files, git, browser, APIs | Sandboxed code interpreter, limited tool use |
| **Always on** | Runs 24/7 as a background service | Only active when you have the tab open |
| **Channel-native** | Control from Telegram, WhatsApp, Discord, CLI | Web/app interface only |

### What You Must Know

> **Important disclaimers before you dive in:**

1. **It's new** — OpenClaw is actively evolving. Expect rough edges and breaking changes.
2. **Security issues** — This is an AI agent with real system access. Be careful.
   - **Hackers** — If someone gains access to your agent, they have access to your machine. Secure your channels and API keys.
   - **Limit personal info** — Don't feed it passwords, bank details, or deeply sensitive data. Treat it like a junior employee — helpful but not fully trusted yet.
3. **Takes a while to really set it up** — The initial setup is worth it, but don't expect plug-and-play.
4. **It's not cheap** — You'll need API keys for LLMs (OpenAI, Anthropic, etc.), and token costs add up with heavy usage.

### How to Install OpenClaw

#### Choosing Your Machine

- **Best Option: A dedicated Mac** — An old or new Mac (Mac mini, MacBook, etc.) that can run 24/7. macOS is the best-supported platform.
- **VPS (Virtual Private Server)** — If you don't have a spare machine:
  - [Hostinger](https://hostinger.com)
  - [DigitalOcean](https://digitalocean.com)
  - Any Linux VPS with Node.js support

#### Installing OpenClaw & Dependencies

```bash
# Install OpenClaw globally
npm install -g openclaw

# Run the setup wizard
openclaw setup
```

#### Required Setup

1. **Cursor Pro Subscription** — You'll need a Cursor Pro subscription for the coding agent capabilities.
   - How to get your token: Go to Cursor settings → API → Copy your token

2. **Telegram Setup** — Connect your Telegram bot for remote control:
   ```bash
   openclaw channels login --channel telegram
   ```

3. **First Encounter** — Once set up, give it a test run. Send a message via Telegram and watch it respond.

#### Optional Setup

##### Email Setup
Setting up email allows OpenClaw to send you daily briefings, reports, and notifications.

1. **Cheap domain from [Namecheap](https://namecheap.com)** — Get a domain for sending emails
2. **[Cloudflare](https://cloudflare.com) DNS** — Point your domain's DNS to Cloudflare for management
3. **[Resend](https://resend.com/) for email** — Simple email sending API. Just get an API key. Note: Resend can only *send* email, not receive.
4. **[Zapier MCP](https://mcp.zapier.com/)** — For broader email and app integrations (Gmail, Mailchimp, etc.)

##### Cron Jobs
Cron jobs let OpenClaw perform tasks on a schedule — daily briefings, reminders, automated reports, and more. See the [Cron Jobs section](#cron-jobs-scheduled-automation) below for full details.

---

## Chapter 2: OpenClaw Real Use Cases

### General Use Case

#### Daily Briefing via Email or Telegram (Cron Job)

One of the most practical first use cases: have OpenClaw send you a daily briefing every morning — weather, calendar, news, task summaries — delivered straight to Telegram or email.

**How it works:** A cron job fires at your chosen time, OpenClaw gathers the info, and delivers it to your Telegram chat.

##### Setting Up a Cron Job for Telegram Delivery

**Prerequisites:**
- OpenClaw gateway running (`openclaw gateway status`)
- Telegram channel connected (`openclaw channels list`)
- Your Telegram chat ID (numeric, e.g. `7803638565`)

**The pattern:** Use a `systemEvent` cron job that fires `openclaw agent` with `--deliver` to push the message to Telegram.

**Step 1: Find your Telegram Chat ID**

Send any message to your bot on Telegram first, then run:
```bash
openclaw channels list
```

**Method 1: Using the Cron Tool (Recommended)**
```json
{
  "schedule": { "kind": "every", "everyMs": 3600000 },
  "payload": {
    "kind": "systemEvent",
    "text": "Send this message to Telegram chat <YOUR_CHAT_ID>: 'Your message here'"
  },
  "sessionTarget": "main"
}
```

**Method 2: CLI Direct**
```bash
openclaw agent \
  --channel telegram \
  --to <CHAT_ID> \
  --message "Your message here" \
  --deliver
```

**Schedule Types:**

| Type | Example | Description |
|------|---------|-------------|
| `every` | `{"kind":"every","everyMs":3600000}` | Every 1 hour |
| `cron` | `{"kind":"cron","expr":"0 9 * * *","tz":"Africa/Lagos"}` | Daily at 9 AM |
| `at` | `{"kind":"at","at":"2026-03-29T08:00:00Z"}` | One-shot at specific time |

**Example: Daily Motivational Quote at 8 AM**
```json
{
  "schedule": { "kind": "cron", "expr": "0 8 * * *", "tz": "Africa/Lagos" },
  "payload": {
    "kind": "systemEvent",
    "text": "Send a fresh motivational quote to Telegram chat <YOUR_CHAT_ID>. Pick something punchy and real."
  },
  "sessionTarget": "main"
}
```

**Example: Drink Water Reminder Every 2 Hours**
```json
{
  "schedule": { "kind": "every", "everyMs": 7200000 },
  "payload": {
    "kind": "systemEvent",
    "text": "Send a drink water reminder to Telegram chat <YOUR_CHAT_ID>: Hey! Time to drink water!"
  },
  "sessionTarget": "main"
}
```

**Key Rules:**
1. Always use `sessionTarget: "main"` for `systemEvent` payloads
2. Always include the chat ID in the event text — the agent needs it to route correctly
3. The delivery command is: `openclaw agent --channel telegram --to <id> --message '...' --deliver`
4. Don't use `agentTurn` payloads for Telegram delivery — those run in isolated sessions
5. Telegram must have an active session — user must have sent at least one message to the bot first

**Troubleshooting:**

| Issue | Fix |
|-------|-----|
| Message not arriving | Check `openclaw channels list` — Telegram must show `configured, enabled` |
| Gateway not running | Run `openclaw gateway start` |
| Wrong chat ID | Send a message to the bot, then check session list |
| `--to` flag error | Use numeric chat ID only, no `+` prefix |

---

### Marketing Use Case

OpenClaw acts like a tireless digital marketing employee — monitoring, creating, scheduling, and reporting without manual intervention.

#### 1. Lead Generation & CRM Automation
When a new lead fills out a form, OpenClaw can automatically research their company, find their LinkedIn profile, assess their needs, pull relevant case studies, and send a personalized follow-up email — all within minutes. It can log everything to a CRM (via Zapier MCP or direct API), then schedule follow-ups if there's no reply after 3 days.

#### 2. Social Media Management
- Automatically draft and schedule posts across platforms (Twitter/X, LinkedIn, Instagram) using connected tools.
- Monitor brand mentions and competitor activity via web search.
- Run a cron job to post daily content without manual input.
- Real example: one user had OpenClaw autonomously manage TikTok marketing — creating slideshows, AI-generated promo videos, and posting them on a schedule.

#### 3. Email Marketing
- Connect to email tools (Gmail via `gog` skill, or SMTP via `himalaya`) to send campaigns, newsletters, or personalized drip sequences.
- Segment audiences based on behavior and send targeted content automatically.

#### 4. Content Planning & Strategy
- Monitor competitor blogs and RSS feeds (via `blogwatcher` skill) and surface trending topics.
- Generate weekly content calendars based on what's performing in your niche.
- Research SEO keywords and suggest topics that align with audience intent.

#### 5. YouTube & Video Analytics
- Connect to YouTube via Zapier MCP to track video performance (views, engagement, subscribers).
- Get automated weekly reports on channel growth delivered to Telegram or email.
- Automate thumbnail updates, playlist additions, and video descriptions.

#### 6. Reporting & Analytics
- Pull data from Google Sheets, analytics APIs, or ad platforms and compile performance dashboards.
- Schedule weekly marketing summaries delivered directly to your Telegram or email.
- Auto-generate slide decks or reports from raw data.

#### 7. Personalized Outreach at Scale
- Combine web research + email tools to send hyper-personalized cold outreach that sounds human.
- Track replies and automatically follow up or move leads through a pipeline.

#### Key Integrations for Marketers

| Tool | What It Enables |
|------|----------------|
| Zapier MCP | 5,000+ app connections (Mailchimp, HubSpot, Ads, etc.) |
| Google Sheets (`gog` skill) | Data logging, campaign tracking |
| Gmail (`gog` skill) | Email campaigns, outreach |
| Blog Watcher skill | RSS/feed monitoring for trends |
| Web Search | Competitor research, trend spotting |
| Cron Jobs | Scheduled posts, reports, follow-ups |
| Telegram/WhatsApp | Instant notifications and summaries |

#### Why OpenClaw Beats Manual Marketing

- **Always on** — runs 24/7 on your machine, no subscription to marketing tools needed
- **Private** — your leads and campaign data never leave your machine
- **Extensible** — add any API or tool via skills or Zapier
- **Conversational** — control everything via Telegram, WhatsApp, or Discord
- **Proactive** — heartbeat system means it surfaces opportunities *before* you ask

---

### Content Creation Use Case

OpenClaw turns content creation from a manual, repetitive grind into an automated, intelligent pipeline. It can research, write, edit, publish, and track content across multiple platforms.

#### 1. Blog & Article Writing
- Give OpenClaw a topic and it will research it (web search + RSS feeds), outline the piece, write a full draft, and save it to your preferred location.
- It can pull from multiple sources, fact-check claims, and format in Markdown or HTML.
- Integrate with Obsidian or Bear Notes for a seamless writing workflow.

#### 2. Short-Form Video Pipeline (YouTube Shorts, TikToks, Reels)
One of the most powerful real-world use cases: a full short-form video content pipeline.
- OpenClaw can identify trending topics, write scripts, generate voiceovers (via ElevenLabs/`sag` skill), create caption files, and organize assets for editing.
- Real example: a user built a "No AI Slop" content system — OpenClaw researches genuine insights, writes unique scripts, and prepares everything for filming.

#### 3. YouTube Video Support
- Write video scripts, titles, descriptions, and tags optimized for search.
- Auto-generate timestamps from a transcript (using Whisper for transcription).
- Create chapter markers, pinned comments, and end screen copy.

#### 4. Social Media Content Calendar
- Plan and generate weeks of content in one session.
- Repurpose long-form content (blog posts, videos) into tweets, LinkedIn posts, and Instagram captions.
- Schedule posts via connected tools (Buffer, Zapier, or direct API).

#### 5. Newsletter & Email Content
- Research and write weekly newsletters with curated links, original commentary, and CTAs.
- Personalize content for different audience segments.
- Send via Gmail, Resend, or other email tools.

#### 6. Podcast Show Notes & Transcription
- Transcribe audio files using Whisper (`openai-whisper-api` skill).
- Generate show notes, summaries, quotes, and SEO descriptions from transcripts.
- Create social clips and highlight reels from key moments.

#### 7. Image & Visual Asset Support
- Analyze images with vision tools to write alt text, captions, or descriptions.
- Generate spectrograms and visual summaries for audio content (`songsee` skill).
- Extract key frames from videos for thumbnails (`video-frames` skill).

#### 8. Content Research & Trend Monitoring
- Monitor blogs, RSS feeds, and news sources for trending topics in your niche.
- Surface content gaps and opportunity areas automatically.
- Compile research briefs before writing sessions.

#### Content Workflow Example

```
User: "Write a YouTube script about RAG systems for beginners"

OpenClaw:
1. Web searches for latest RAG developments
2. Pulls top-performing YouTube videos on the topic
3. Outlines a 10-minute script with hook, body, CTA
4. Writes full script with B-roll suggestions
5. Generates title options and description
6. Saves everything to /Projects/YouTube/rag-beginners/
7. Notifies you on Telegram: "Script ready!"
```

#### Key Integrations for Content Creators

| Tool | What It Enables |
|------|----------------|
| `sag` (ElevenLabs) | AI voiceovers and TTS narration |
| `openai-whisper-api` | Audio transcription |
| `video-frames` (ffmpeg) | Extract frames/clips from video |
| `songsee` | Audio visualizations |
| `gifgrep` | GIF and media search |
| `blogwatcher` | RSS/feed monitoring |
| Obsidian / Bear Notes | Note-taking and content organization |
| Web Search | Research and trend spotting |
| Google Sheets | Content calendar tracking |
| Zapier MCP | Publish to Buffer, Notion, CMS platforms |

#### Why OpenClaw for Content Creators

- **Research + Write in one flow** — no tab-switching or copy-pasting between tools
- **Consistent output** — your tone, style, and brand voice baked into `SOUL.md`
- **Multi-format** — same idea becomes a blog, tweet thread, YouTube script, and newsletter
- **Private** — your content ideas and drafts stay on your machine
- **Asynchronous** — queue up 10 pieces of content, come back when they're done

#### Pro Tips

- Store your brand voice in `SOUL.md` so every piece of content sounds like you
- Use `HEARTBEAT.md` to have OpenClaw surface trending topics every few hours
- Set cron jobs to auto-research and draft content overnight
- Connect Bear Notes or Obsidian as your content vault

---

### Developer Use Case

OpenClaw is, at its core, a developer's tool. It bridges the gap between "AI that chats" and "AI that ships."

#### 1. Coding Agent (Build Features Autonomously)
- Delegate full coding tasks to sub-agents (Codex, Claude Code, OpenCode, Pi).
- Example: "Build a REST API for user auth with JWT" — OpenClaw spawns a coding agent, it writes the code, runs tests, and commits — you get a Telegram message when it's done.
- Run multiple agents in parallel using git worktrees for simultaneous feature development.
- Trigger coding tasks remotely from your phone via Telegram.

#### 2. GitHub Automation
- Monitor PRs, issues, and CI runs via the `github` skill (`gh` CLI).
- Auto-assign issues to coding agents for fixing.
- Review PRs: spawn a Codex agent in a temp dir, get a review summary delivered to Telegram.
- Batch PR reviews: deploy an army of Codex agents, one per PR, running in parallel.
- Post review comments, approve PRs, and merge — all via chat.

#### 3. DevOps & Shell Automation
- Execute shell commands, run scripts, manage services — all via natural language.
- Monitor server health, restart services, tail logs.
- Set up cron jobs for automated builds, deploys, or health checks.
- SSH into remote machines and run operations (via TOOLS.md config).

#### 4. MCP Server Integration
- Connect any MCP (Model Context Protocol) server via `mcporter`.
- Access Zapier (5000+ apps), Notion, Linear, GitHub, and custom APIs through a unified interface.
- Call MCP tools directly: `mcporter call zapier.google_sheets_create_spreadsheet`

#### 5. Local File & Code Operations
- Read, write, and edit files directly on your machine.
- Search codebases, refactor modules, update documentation.
- Apply patches, resolve merge conflicts, generate boilerplate.

#### 6. Sub-Agent Orchestration
- Spawn isolated sub-agents for parallel workstreams.
- Monitor agent progress, steer agents mid-task, or kill runaway processes.
- Use `sessions_spawn` for ACP harness agents (Claude Code, Codex) in thread-bound sessions.

#### 7. Browser Automation
- Three browser modes: standard, CDP, and Peekaboo (macOS UI automation).
- Scrape web pages, fill forms, take screenshots, interact with web UIs.
- Automate repetitive browser-based workflows.

#### 8. API Development & Testing
- Test endpoints, inspect responses, and iterate on APIs conversationally.
- Connect to external APIs via direct HTTP or MCP tools.
- Generate OpenAPI specs and client code from existing endpoints.

#### 9. Database & Data Operations
- Read/write to Google Sheets as a lightweight database (via `gog` skill).
- Execute queries, transform data, and generate reports.
- Pipe data between tools (API → transform → Sheets → notify).

#### 10. Skill Development
- Build custom skills (SKILL.md + scripts) for any repeated workflow.
- Publish skills to ClawhHub marketplace for the community.
- Skills are just Markdown + shell scripts — no framework lock-in.

#### Developer Workflow Example

```
Scenario: Fix a GitHub bug report, end-to-end

1. OpenClaw detects new issue via heartbeat (GitHub skill)
2. Reads issue, understands the bug
3. Creates a git worktree: /tmp/fix-issue-42
4. Spawns Codex agent with the bug description
5. Codex finds root cause, writes fix, adds test
6. OpenClaw reviews diff, runs tests
7. Creates PR with description and links issue
8. Notifies you on Telegram: "PR #43 ready for review"
```

#### Key Tools & Skills for Developers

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

#### Tool Groups (Built-in)

| Group | Tools |
|-------|-------|
| `group:runtime` | exec, bash, process |
| `group:fs` | read, write, edit, apply_patch |
| `group:sessions` | sessions_list, sessions_history, sessions_send, sessions_spawn |
| `group:memory` | memory_search, memory_get |
| `group:web` | web_search, web_fetch |

#### Advanced Patterns

**Parallel Development Army**
```bash
# Create worktrees for 3 features
git worktree add -b feature/auth /tmp/feat-auth main
git worktree add -b feature/api /tmp/feat-api main
git worktree add -b feature/ui /tmp/feat-ui main

# Spawn Codex in each — all run in parallel
# OpenClaw monitors and notifies when each is done
```

**Remote Development**
- OpenClaw on a Mac mini at home
- You're on your phone → Telegram message: "Add dark mode to the dashboard"
- Codex runs, commits, opens PR — you review from your phone

**Agent-Owned Automation**
- OpenClaw runs as a background service (LaunchAgent on macOS)
- Heartbeat every 10-30 minutes checks for new issues, failing tests, PR comments
- Responds autonomously to routine tasks, escalates edge cases to you

---

## Chapter 3: Staying Safe & Final Takeaways

### Staying Safe

#### Prompt Injection
Be aware that AI agents can be manipulated through prompt injection — malicious instructions hidden in websites, documents, or user inputs that trick the agent into doing something unintended. Mitigations:
- Limit what tools and permissions your agent has access to
- Review agent actions before they execute destructive commands
- Don't let the agent browse untrusted websites with full tool access
- Keep sensitive credentials out of the agent's context

#### General Security Best Practices
- Run OpenClaw on a dedicated machine, not your primary workstation
- Use strong, unique API keys and rotate them regularly
- Monitor your agent's activity logs
- Be cautious with MCP servers from untrusted sources
- Don't give the agent root/admin access unless absolutely necessary

### Final Takeaways

- OpenClaw is a powerful tool that grows with you — invest time in setting it up properly
- Start small (daily briefings, simple automation) and expand as you get comfortable
- The skills system means your agent gets more capable over time
- Join the community to learn from others and share your workflows
- This is the future of personal computing — an AI that *does*, not just one that *talks*

---

## Use Case Library

Additional resources and examples:

- [OpenClaw Use Cases Overview](https://www.youtube.com/watch?v=fd4k16REDOU)
- [OpenClaw Advanced Workflows](https://www.youtube.com/watch?v=M-3w1wEv0M0&t=6s)

---

## Quick Reference: Getting Started Checklist

1. Install OpenClaw: `npm install -g openclaw`
2. Run setup: `openclaw setup`
3. Connect Telegram: `openclaw channels login --channel telegram`
4. Install coding-agent skill: `openclaw skills install coding-agent`
5. Install github skill: `openclaw skills install github`
6. Set up MCP tools: `mcporter config add <server>`
7. Set up email (optional): domain + Cloudflare DNS + Resend API key
8. Configure `HEARTBEAT.md` with your workflow checks
9. Set up cron jobs for recurring tasks
10. Start building
