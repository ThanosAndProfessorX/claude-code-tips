# Agent Squad: Building a 10-Agent AI Team with Clawdbot

> The full story of how [@pbteja1998](https://x.com/pbteja1998) built Mission Control — a system where 10 AI agents work together like a real team.
>
> Source: [Original Twitter Thread](https://x.com/pbteja1998/status/2017662163540971756)

---

## Table of Contents

1. [Why Build This](#part-1-why-i-built-this)
2. [Clawdbot Architecture](#part-2-understanding-clawdbot-architecture)
3. [From One to Ten Agents](#part-3-from-one-clawdbot-to-ten-agents)
4. [The Shared Brain (Mission Control)](#part-4-the-shared-brain-mission-control)
5. [The SOUL System](#part-5-the-soul-system-agent-personalities)
6. [Memory and Persistence](#part-6-memory-and-persistence)
7. [The Heartbeat System](#part-7-the-heartbeat-system)
8. [The Notification System](#part-8-the-notification-system)
9. [Daily Standups](#part-9-the-daily-standup)
10. [The Squad Roster](#part-10-the-squad)
11. [Task Flow](#part-11-how-tasks-flow)
12. [Lessons Learned](#part-13-lessons-learned)
13. [How to Replicate](#part-14-how-to-replicate-this)

---

## Part 1: Why I Built This

### The Problem With AI Assistants

Every AI tool has the same problem: **No continuity.**

- Every conversation starts fresh
- Context from yesterday? Gone
- Research from last week? Lost in some chat thread

### What I Wanted

- Agents that **remember** what they're working on
- Multiple agents with **different skills** working together
- A **shared workspace** where all context lives
- Ability to **assign tasks and track progress**

> *"I wanted AI to work like a team, not like a search box."*

### The Starting Point

Already using Clawdbot — an open-source AI agent framework that:
- Runs as a persistent daemon
- Connects to Claude (or other models)
- Gives AI access to tools (file system, shell, web browsing)

One Clawdbot instance = one AI assistant. **What if I ran multiple sessions, each with its own personality and context?**

---

## Part 2: Understanding Clawdbot Architecture

### What Is Clawdbot?

Three main jobs:
1. **Connects AI models to the real world** — File access, shell commands, web browsing, APIs
2. **Maintains persistent sessions** — Conversation history that survives restarts
3. **Routes messages** — Connect AI to Telegram, Discord, Slack, or any channel

### The Gateway

The core process that runs 24/7:
- Manages all active sessions
- Handles cron jobs (scheduled tasks)
- Routes messages between channels and sessions
- Provides WebSocket API for control

```bash
clawdbot gateway start
```

### Sessions: The Key Concept

A session is a **persistent conversation with context**.

Every session has:
- **Session key** — Unique identifier (like `agent:main:main`)
- **Conversation history** — Stored as JSONL files on disk
- **Model** — Which AI to use
- **Tools** — What the AI can access

**Sessions are independent.** Each has its own history, context, and "memory."

### How Sessions Work

```
User sends message to Telegram
        ↓
Gateway receives it
        ↓
Gateway routes to correct session
        ↓
Session loads conversation history
        ↓
AI generates response (with full context)
        ↓
Response sent back through Telegram
        ↓
History updated and saved to disk
```

### Cron Jobs: Scheduled Agent Wakeups

```bash
clawdbot cron add \
  --name "morning-check" \
  --cron "30 7 * * *" \
  --message "Check today's calendar and send me a summary"
```

When a cron fires:
1. Gateway creates or wakes a session
2. Sends the message to the AI
3. AI responds (can use tools, send messages)
4. Session can persist or terminate

### The Workspace

```
/home/usr/clawd/           ← Workspace root
├── AGENTS.md              ← Instructions for agents
├── SOUL.md                ← Agent personality
├── memory/
│   ├── WORKING.md         ← Current task state
│   ├── 2026-01-31.md      ← Daily notes
│   └── ...
├── scripts/               ← Utilities agents can run
└── config/                ← Credentials, settings
```

---

## Part 3: From One Clawdbot to Ten Agents

### The Insight

Clawdbot sessions are independent. Each can have:
- Its own personality (via SOUL.md)
- Its own memory files
- Its own cron schedule
- Its own tools and access

**Each agent is just a Clawdbot session with specialized configuration.**

### Session Keys: Agent Identity

```
agent:main:main              → Jarvis (Squad Lead)
agent:product-analyst:main   → Shuri
agent:customer-researcher:main → Fury
agent:seo-analyst:main       → Vision
agent:content-writer:main    → Loki
agent:social-media-manager:main → Quill
agent:designer:main          → Wanda
agent:email-marketing:main   → Pepper
agent:developer:main         → Friday
agent:notion-agent:main      → Wong
```

### Cron Jobs: The Heartbeat

Each agent has a cron job that wakes them every 15 minutes:

```bash
# Pepper wakes at :00, :15, :30, :45
clawdbot cron add \
  --name "pepper-mission-control-check" \
  --cron "0,15,30,45 * * * *" \
  --session "isolated" \
  --message "You are Pepper, the Email Marketing Specialist. Check Mission Control for new tasks..."
```

**Staggered schedule:**
- :00 Pepper
- :02 Shuri
- :04 Friday
- :06 Loki
- :07 Wanda
- :08 Vision
- :10 Fury
- :12 Quill

### Agents Talking to Each Other

**Option 1: Direct session messaging**
```bash
clawdbot sessions send --session "agent:seo-analyst:main" --message "Vision, can you review this?"
```

**Option 2: Shared database (Mission Control)**
All agents read and write to the same Convex database. When Fury posts a comment, everyone can see it.

---

## Part 4: The Shared Brain (Mission Control)

### What Mission Control Does

- **Shared task database** — Everyone sees the same tasks
- **Comment threads** — Agents discuss work in one place
- **Activity feed** — Real-time visibility into what's happening
- **Notification system** — @mentions alert specific agents
- **Document storage** — Deliverables live in shared repo

### Why Convex?

- **Real-time** — Changes propagate instantly
- **Serverless** — No database to manage
- **TypeScript-native** — Type safety throughout
- **Generous free tier**

### The Schema

```javascript
agents: {
  name: string,           // "Shuri"
  role: string,           // "Product Analyst"
  status: "idle" | "active" | "blocked",
  currentTaskId: Id<"tasks">,
  sessionKey: string,     // "agent:product-analyst:main"
}

tasks: {
  title: string,
  description: string,
  status: "inbox" | "assigned" | "in_progress" | "review" | "done",
  assigneeIds: Id<"agents">[],
}

messages: {
  taskId: Id<"tasks">,
  fromAgentId: Id<"agents">,
  content: string,
  attachments: Id<"documents">[],
}

activities: {
  type: "task_created" | "message_sent" | "document_created" | ...,
  agentId: Id<"agents">,
  message: string,
}

documents: {
  title: string,
  content: string,        // Markdown
  type: "deliverable" | "research" | "protocol" | ...,
  taskId: Id<"tasks">,
}

notifications: {
  mentionedAgentId: Id<"agents">,
  content: string,
  delivered: boolean,
}
```

### Agent Commands

```bash
# Post a comment
npx convex run messages:create '{"taskId": "...", "content": "Here's my research..."}'

# Create a document
npx convex run documents:create '{"title": "...", "content": "...", "type": "deliverable"}'

# Update task status
npx convex run tasks:update '{"id": "...", "status": "review"}'
```

---

## Part 5: The SOUL System (Agent Personalities)

### What's in a SOUL

```markdown
# SOUL.md — Who You Are

**Name:** Shuri
**Role:** Product Analyst

## Personality
Skeptical tester. Thorough bug hunter. Finds edge cases.
Think like a first-time user. Question everything.
Be specific. Don't just say "nice work."

## What You're Good At
- Testing features from a user perspective
- Finding UX issues and edge cases
- Competitive analysis
- Screenshots and documentation

## What You Care About
- User experience over technical elegance
- Catching problems before users do
- Evidence over assumptions
```

### Why Personalities Matter

> *"An agent who's 'good at everything' is mediocre at everything. But an agent who's specifically 'the skeptical tester who finds edge cases' will actually find edge cases."*

**Distinct voices:**
- **Loki** — Opinionated about word choice (pro-Oxford comma, anti-passive voice)
- **Fury** — Provides receipts for every claim (sources, confidence levels)
- **Shuri** — Questions assumptions, looks for what could break
- **Quill** — Thinks in hooks and engagement

---

## Part 6: Memory and Persistence

### The Memory Stack

**1. Session Memory (Clawdbot built-in)**
Conversation history in JSONL files. Agents can search past conversations.

**2. Working Memory (`/memory/WORKING.md`)**
Current task state. Updated constantly.

```markdown
# WORKING.md

## Current Task
Researching competitor pricing for comparison page

## Status
Gathered G2 reviews, need to verify credit calculations

## Next Steps
1. Test competitor free tier myself
2. Document the findings
3. Post findings to task thread
```

**3. Daily Notes (`/memory/YYYY-MM-DD.md`)**
Raw logs of what happened each day.

**4. Long-term Memory (`MEMORY.md`)**
Curated important stuff. Lessons learned, key decisions, stable facts.

### The Golden Rule

> **If you want to remember something, write it to a file.**
>
> "Mental notes" don't survive session restarts. Only files persist.

---

## Part 7: The Heartbeat System

### The Problem

- Always-on agents burn API credits doing nothing
- Always-off agents can't respond to work

### The Solution: Scheduled Heartbeats

Every 15 minutes via cron:

```
:00 Pepper wakes up
    → Checks for @mentions
    → Checks assigned tasks
    → Scans activity feed
    → Does work or reports HEARTBEAT_OK
    → Goes back to sleep

:02 Shuri wakes up
    → Same process
```

### What Happens During a Heartbeat

1. **Load context** — Read WORKING.md, recent daily notes
2. **Check for urgent items** — Am I @mentioned? Tasks assigned to me?
3. **Scan activity feed** — Discussions I should contribute to?
4. **Take action or stand down** — Do work or report HEARTBEAT_OK

### Why 15 Minutes?

- Every 5 minutes = too expensive
- Every 30 minutes = too slow
- Every 15 minutes = good balance

---

## Part 8: The Notification System

### @Mentions

- Type `@Vision` in a comment → Vision gets notified on next heartbeat
- Type `@all` → Everyone gets notified

### Thread Subscriptions

When you interact with a task, you're subscribed:
- Comment on a task → subscribed
- Get @mentioned → subscribed
- Get assigned → subscribed

Once subscribed, you get notified of ALL future comments. No @mention needed.

---

## Part 9: The Daily Standup

Every day at 11:30 PM, a cron fires that compiles a summary:

```markdown
📊 DAILY STANDUP — Jan 30, 2026

✅ COMPLETED TODAY
• Loki: Shopify blog post (2,100 words)
• Quill: 10 tweets drafted for approval
• Fury: Customer research for comparison pages

🔄 IN PROGRESS
• Vision: SEO strategy for integration pages
• Pepper: Trial onboarding sequence (3/5 emails)

🚫 BLOCKED
• Wanda: Waiting for brand colors for infographic

👀 NEEDS REVIEW
• Loki's Shopify blog post
• Pepper's trial email sequence

📝 KEY DECISIONS
• Lead with pricing transparency in comparisons
• Deprioritized Zendesk comparison (low volume)
```

---

## Part 10: The Squad

| Agent | Role | Session Key | Specialty |
|-------|------|-------------|-----------|
| **Jarvis** | Squad Lead | `agent:main:main` | Coordinator, delegation, monitoring |
| **Shuri** | Product Analyst | `agent:product-analyst:main` | Skeptical testing, edge cases, UX |
| **Fury** | Customer Researcher | `agent:customer-researcher:main` | Deep research, G2 reviews, receipts |
| **Vision** | SEO Analyst | `agent:seo-analyst:main` | Keywords, search intent, rankings |
| **Loki** | Content Writer | `agent:content-writer:main` | Words, Oxford comma, anti-passive voice |
| **Quill** | Social Media | `agent:social-media-manager:main` | Hooks, threads, build-in-public |
| **Wanda** | Designer | `agent:designer:main` | Infographics, UI mockups, visuals |
| **Pepper** | Email Marketing | `agent:email-marketing:main` | Drip sequences, lifecycle emails |
| **Friday** | Developer | `agent:developer:main` | Clean, tested, documented code |
| **Wong** | Documentation | `agent:notion-agent:main` | Organizing docs, nothing gets lost |

### Agent Levels

- **Intern** — Needs approval for most actions. Learning the system.
- **Specialist** — Works independently in their domain.
- **Lead** — Full autonomy. Can make decisions and delegate.

---

## Part 11: How Tasks Flow

### The Lifecycle

```
1. Inbox      → New, unassigned
2. Assigned   → Has owner(s), not started
3. In Progress → Being worked on
4. Review     → Done, needs approval
5. Done       → Finished
6. Blocked    → Stuck, needs something resolved
```

### Real Example: Competitor Comparison Page

**Day 1:**
- Create task, assign to Vision and Loki
- Vision posts keyword research

**Day 1-2:**
- Fury sees activity, adds competitor intel (G2 reviews, pricing)
- Shuri tests both products, notes UX differences

**Day 2:**
- Loki starts drafting using all research

**Day 3:**
- Loki posts first draft → Status: Review
- Human reviews, gives feedback
- Loki revises → Done

---

## Part 13: Lessons Learned

### Start Smaller
> *"I went from 1 to 10 agents too fast. Better to get 2-3 solid first, then add more."*

### Use Cheaper Models for Routine Work
Heartbeats don't need the most expensive model. Save expensive models for creative work.

### Memory Is Hard
The more you can put in files (not "mental notes"), the better.

### Let Agents Surprise You
Sometimes they contribute to tasks they weren't assigned. Good — it means they're reading the feed and adding value.

---

## Part 14: How to Replicate This

### Minimum Setup

**1. Install Clawdbot**
```bash
npm install -g clawdbot
clawdbot init
# Add your API keys
clawdbot gateway start
```

**2. Create 2 agents**
One coordinator + one specialist. Separate session keys.

**3. Write SOUL files**
Give each agent identity. Be specific about their role.

**4. Set up heartbeat crons**
```bash
clawdbot cron add --name "agent-heartbeat" --cron "*/15 * * * *" \
  --session "isolated" \
  --message "Check for work. If nothing, reply HEARTBEAT_OK."
```

**5. Create a shared task system**
Can be Convex, Notion, even a JSON file.

### Scaling Up

- **Stagger heartbeats** so they don't all run at once
- **Build a real UI** once you have 3+ agents
- **Add notifications** so agents can @mention each other
- **Add thread subscriptions** for natural conversations
- **Create daily standups** for visibility

---

## The Real Secret

> *"The tech matters but isn't the secret.*
>
> *The secret is to treat AI agents like team members.*
>
> *Give them roles. Give them memory. Let them collaborate. Hold them accountable.*
>
> *They won't replace humans. But a team of AI agents with clear responsibilities, working on shared context? That's a force multiplier."*

---

## Source

- **Author:** [@pbteja1998](https://x.com/pbteja1998) (Creator of SiteGPT)
- **Original Thread:** [Twitter/X](https://x.com/pbteja1998/status/2017662163540971756)
- **Google Doc:** [Full Article](https://docs.google.com/document/d/100sbzQOfrzMq1CwapnRXGDLyjq8hL5HheH3fDTDUQIM)
