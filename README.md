# Claude Code Tips from the Team

> Tips for using Claude Code, sourced directly from **Boris Cherny** (@bcherny) — the creator of Claude Code — and the Claude Code team at Anthropic.
>
> *"Remember: there is no one right way to use Claude Code — everyone's setup is different. You should experiment to see what works for you!"*

---

## 1. Do More in Parallel

**The single biggest productivity unlock.**

Spin up 3–5 git worktrees at once, each running its own Claude session in parallel.

```bash
# Create a worktree
$ git worktree add .claude/worktrees/my-worktree origin/main

# Navigate and start Claude
$ cd .claude/worktrees/my-worktree && claude
```

Boris personally uses multiple git checkouts, but most of the Claude Code team prefers worktrees.

---

## 2. Start Every Complex Task in Plan Mode

Pour your energy into the plan so Claude can 1-shot the implementation.

**Team approaches:**
- One person has one Claude write the plan, then spins up a **second Claude to review it as a staff engineer**
- Another says the moment something goes sideways, they stop and switch to plan mode

```
> Try "refactor cli.tsx"
|| plan mode on (shift+Tab to cycle)
```

---

## 3. Invest in Your CLAUDE.md

After every correction, end with:

> *"Update your CLAUDE.md so you don't make that mistake again."*

Claude is eerily good at writing rules for itself.

**Ruthlessly edit your CLAUDE.md over time. Keep iterating.**

```
Memory files · /memory
├── ~/.claude/CLAUDE.md: 76 tokens
└── CLAUDE.md: 4k tokens
```

---

## 4. Create Your Own Skills

Commit them to git. Reuse across every project.

**Tips from the team:**
- If you do something more than once a day, turn it into a skill or command
- Build a `/techdebt` slash command and run it at the end of every session to find and kill duplicated code

📚 [Extend Claude with skills - Claude Code Docs](https://code.claude.com)

---

## 5. Claude Fixes Most Bugs By Itself

Here's how the team does it:

1. **Enable the Slack MCP**, then paste a Slack bug thread into Claude and just say `"fix."` Zero context switching required.

2. Or, just say **"Go fix the failing CI tests."** Don't micromanage how.

3. **Point Claude at docker logs** to debug production issues

```
> fix this https://ant.slack.com/archives/...
● slack - search_public (MCP)(query: "in:C07VBS..."
```

---

## 6. Level Up Your Prompting

### a. Challenge Claude
Say: *"Grill me on these changes and don't make a PR until I pass your test."*

Make Claude be your reviewer.

Or, say *"Prove to me this works"* and have Claude diff behavior between main and your feature branch.

### b. After a mediocre response
Push back. Ask for better. Claude responds well to high expectations.

---

## 7. Terminal & Environment Setup

**The team loves [Ghostty](https://ghostty.org)!**

Multiple people like its:
- Synchronized rendering
- 24-bit color
- Proper unicode support

**For easier Claude-juggling:**
Use `/statusline` to customize your status bar to always show context usage and current git branch.

```
┌──────────────────────────────────────────────┐
│ 1  │ ●2  │  3  │  4  │                       │
│ × * Claude Code (node)                       │
│ Claude Code v2.1.29                          │
│ Opus 4.5 · Claude Enterprise                 │
│ /code/claude                                 │
└──────────────────────────────────────────────┘
```

---

## 8. Use Subagents

### a. Throw more compute at problems
Append **"use subagents"** to any request where you want Claude to throw more compute at the problem.

### b. Keep context clean
Offload individual tasks to subagents to keep your main agent's context window clean and focused.

### c. Route permissions
Route permission requests to Opus 4.5 via a hook — let it decide.

```
> use 5 subagents to explore the codebase

● I'll launch 5 explore agents in parallel to...
● Running 5 Explore agents... (ctrl+o to expand)
  ├─ Explore entry points and startup · 10 t
  │  └─ Bash: Find CLI or main entry files
  ├─ Explore React components structure · 14
  │  └─ Bash: ls -la /Users/boris/code/claud
  ├─ Explore tools implementation · 14 tool
  │  └─ Bash: Find tool implementation files
  ├─ Explore state management · 13 tool uses
  │  └─ Search: **/screens/REPL.tsx
  └─ Explore testing infrastructure · 13 too
     └─ Search: test/mocks/**/*.ts
  ctrl+b to run in background
```

---

## 9. Use Claude for Data & Analytics

Ask Claude Code to use the `bq` CLI to pull and analyze metrics on the fly.

> *"We have a BigQuery skill checked into the codebase, and everyone on the team uses it for analytics queries directly in Claude Code. Personally, I haven't written a line..."*

---

## 10. Learning with Claude

### a. Enable explanatory output
Enable the **"Explanatory"** or **"Learning"** output style in `/config` to have Claude explain the *why* behind its changes.

### b. Visual presentations
Have Claude generate a **visual HTML presentation** explaining unfamiliar concepts or architecture.

---

## Source

These tips come from Boris Cherny's Twitter/X thread on January 31, 2026:
- [@bcherny](https://x.com/bcherny)
- 630K+ views, 17K bookmarks

---

## License

This is a collection of publicly shared tips. All credit to Boris Cherny and the Claude Code team at Anthropic.

---

## 📊 Team Best Practices

See **[TEAM-PRACTICES.md](./TEAM-PRACTICES.md)** for a comprehensive breakdown of how 10 different Anthropic teams use Claude Code:

| Team | Focus Area |
|------|------------|
| Data Infrastructure | Kubernetes, parallel tasks, documentation |
| Claude Code (Product) | Fast prototyping, auto-accept, self-verification |
| Security Engineering | Terraform, TDD, custom slash commands |
| Inference | ML concepts, code translation, test generation |
| Data Science & ML | Dashboard apps, analytics tools |
| API Knowledge | Workflow planning, debugging, dogfooding |
| Growth Marketing | Ads automation, Figma, sub-agents |
| Product Design | Prototyping, image pasting, GitHub Actions |
| RL Engineering | Supervised autonomy, checkpoints |
| Legal | Workflow automation, accessibility tools |

---

## 🤖 Agent Squad: Multi-Agent Architecture

See **[AGENT-SQUAD.md](./AGENT-SQUAD.md)** for a complete guide on building a 10-agent AI team.

**Key concepts:**
- Running multiple Clawdbot sessions as specialized agents
- Shared Mission Control database (Convex)
- SOUL files for agent personalities
- Heartbeat system (15-min cron wakeups)
- @mention notifications and thread subscriptions
- Daily standups for accountability

**The Squad:**
| Agent | Role |
|-------|------|
| Jarvis | Squad Lead |
| Shuri | Product Analyst |
| Fury | Customer Researcher |
| Vision | SEO Analyst |
| Loki | Content Writer |
| Quill | Social Media |
| Wanda | Designer |
| Pepper | Email Marketing |
| Friday | Developer |
| Wong | Documentation |

---

## 🌙 Nightly Learning Loop

See **[NIGHTLY-LEARNING-LOOP.md](./NIGHTLY-LEARNING-LOOP.md)** for setting up autonomous overnight work.

**The Two-Part Loop:**
1. **10:30 PM** — Compound Review: Extract learnings from day's work, update AGENTS.md
2. **11:00 PM** — Auto-Compound: Pick top priority, implement it, create PR

**You wake up to:**
- Updated AGENTS.md with new patterns learned
- A draft PR implementing your next priority
- Full logs of what happened

*"The agent gets smarter every day because it reads its own updated instructions before each run."*
