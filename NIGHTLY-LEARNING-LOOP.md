# How to Make Your Agent Learn and Ship While You Sleep

> A nightly loop where your agent learns from every thread, compounds knowledge into persistent memory, and ships the next priority item — all while you sleep.
>
> Source: [@ryancarson](https://x.com/ryancarson) - Jan 28, 2026

---

## The Concept

Most developers use AI agents reactively — you prompt, it responds, you move on.

**But what if your agent kept working after you closed your laptop?**

- Reviewed the day's work
- Extracted lessons
- Updated its own instructions
- Picked up the next feature from your backlog

---

## Building Blocks

This setup uses three open-source projects:

1. **[Compound Engineering Plugin](https://github.com/kieranklaassen)** by @kieranklaassen — The original compound engineering skill for Claude Code. Gives your agent the ability to extract and persist learnings from each session.

2. **Compound Product** — The automation layer that turns prioritized reports into shipped PRs. Includes auto-compound.sh script, execution loop, and PRD-to-tasks pipeline.

3. **Ralph** — An autonomous agent loop that can run continuously, picking up tasks and executing them until complete.

### Using Claude Code?

This guide uses Amp, but the same workflow works with Claude Code:
- Replace `amp execute` with `claude -p "..." --dangerously-skip-permissions`
- Update AGENTS.md references to CLAUDE.md

---

## The Two-Part Loop

Two jobs run in sequence every night:

| Time | Job | Purpose |
|------|-----|---------|
| **10:30 PM** | Compound Review | Reviews all threads from last 24 hours, extracts learnings, updates AGENTS.md |
| **11:00 PM** | Auto-Compound | Pulls latest (with fresh learnings), picks #1 priority, implements it, creates PR |

**The order matters.** The review job updates AGENTS.md with patterns and gotchas. The implementation job then benefits from those learnings.

---

## Step 1: The Compound Review Script

This script tells your agent to review all threads and compound any missed learnings:

```bash
#!/bin/bash
# scripts/daily-compound-review.sh
# Runs BEFORE auto-compound.sh to update AGENTS.md with learnings

cd ~/projects/your-project

# Ensure we're on main and up to date
git checkout main
git pull origin main

amp execute "Load the compound-engineering skill. Look through and read each Amp thread from the last 24 hours. For any thread where we did NOT use the Compound Engineering skill to compound our learnings at the end, do so now - extract the key learnings from that thread and update the relevant AGENTS.md files so we can learn from our work and mistakes. Commit your changes and push to main."
```

Make it executable:
```bash
chmod +x scripts/daily-compound-review.sh
```

### What This Does

The agent will:
1. Find all threads from the last 24 hours
2. Check if each thread ended with a "compound" step
3. For threads that didn't, retroactively extract learnings
4. Update relevant AGENTS.md files with patterns, gotchas, and context
5. Commit and push to main

**Your AGENTS.md files become a living knowledge base that grows every night.**

---

## Step 2: The Auto-Compound Script

The implementation engine — reads prioritized reports, picks top item, creates PRD, breaks into tasks, executes:

```bash
#!/bin/bash
# scripts/compound/auto-compound.sh
# Full pipeline: report → PRD → tasks → implementation → PR

set -e
cd ~/projects/your-project

# Source environment
source .env.local

# Fetch latest (including tonight's AGENTS.md updates)
git fetch origin main
git reset --hard origin/main

# Find the latest prioritized report
LATEST_REPORT=$(ls -t reports/*.md | head -1)

# Analyze and pick #1 priority
ANALYSIS=$(./scripts/compound/analyze-report.sh "$LATEST_REPORT")
PRIORITY_ITEM=$(echo "$ANALYSIS" | jq -r '.priority_item')
BRANCH_NAME=$(echo "$ANALYSIS" | jq -r '.branch_name')

# Create feature branch
git checkout -b "$BRANCH_NAME"

# Create PRD
amp execute "Load the prd skill. Create a PRD for: $PRIORITY_ITEM. Save to tasks/prd-$(basename $BRANCH_NAME).md"

# Convert to tasks
amp execute "Load the tasks skill. Convert the PRD to scripts/compound/prd.json"

# Run the execution loop
./scripts/compound/loop.sh 25

# Create PR
git push -u origin "$BRANCH_NAME"
gh pr create --draft --title "Compound: $PRIORITY_ITEM" --base main
```

The `loop.sh` script runs your agent iteratively—one task at a time—until all tasks pass or it hits the iteration limit.

---

## Step 3: Set Up launchd (macOS)

Cron works, but launchd is native to macOS and handles edge cases better.

### Compound Review (10:30 PM)

```xml
<!-- ~/Library/LaunchAgents/com.yourproject.daily-compound-review.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.yourproject.daily-compound-review</string>

  <key>ProgramArguments</key>
  <array>
    <string>/Users/you/projects/your-project/scripts/daily-compound-review.sh</string>
  </array>

  <key>WorkingDirectory</key>
  <string>/Users/you/projects/your-project</string>

  <key>StartCalendarInterval</key>
  <dict>
    <key>Hour</key>
    <integer>22</integer>
    <key>Minute</key>
    <integer>30</integer>
  </dict>

  <key>StandardOutPath</key>
  <string>/Users/you/projects/your-project/logs/compound-review.log</string>

  <key>StandardErrorPath</key>
  <string>/Users/you/projects/your-project/logs/compound-review.log</string>

  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
</dict>
</plist>
```

### Auto-Compound (11:00 PM)

```xml
<!-- ~/Library/LaunchAgents/com.yourproject.auto-compound.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.yourproject.auto-compound</string>

  <key>ProgramArguments</key>
  <array>
    <string>/Users/you/projects/your-project/scripts/compound/auto-compound.sh</string>
  </array>

  <key>WorkingDirectory</key>
  <string>/Users/you/projects/your-project</string>

  <key>StartCalendarInterval</key>
  <dict>
    <key>Hour</key>
    <integer>23</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>

  <key>StandardOutPath</key>
  <string>/Users/you/projects/your-project/logs/auto-compound.log</string>

  <key>StandardErrorPath</key>
  <string>/Users/you/projects/your-project/logs/auto-compound.log</string>

  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
</dict>
</plist>
```

### Load the jobs

```bash
launchctl load ~/Library/LaunchAgents/com.yourproject.daily-compound-review.plist
launchctl load ~/Library/LaunchAgents/com.yourproject.auto-compound.plist
```

### Verify

```bash
launchctl list | grep yourproject
```

---

## Step 4: Keep Your Mac Awake

launchd won't wake a sleeping Mac. Use `caffeinate` to keep it awake during your automation window:

```xml
<!-- ~/Library/LaunchAgents/com.yourproject.caffeinate.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.yourproject.caffeinate</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/caffeinate</string>
    <string>-i</string>
    <string>-t</string>
    <string>32400</string>
  </array>
  <!-- Start at 5pm, keep awake for 9 hours (until 2am) -->
  <key>StartCalendarInterval</key>
  <dict>
    <key>Hour</key>
    <integer>17</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>
</dict>
</plist>
```

Keeps your Mac awake from 5 PM to 2 AM — plenty of time for nightly jobs.

---

## The Compound Effect

### Every Night:

1. **10:30 PM** — Agent reviews day's threads, finds missed learnings, updates AGENTS.md, pushes to main
2. **11:00 PM** — Agent pulls main (with fresh context), picks top priority, implements it, opens PR

### When You Wake Up:

- ✅ Updated AGENTS.md files with patterns your agent learned
- ✅ A draft PR implementing your next priority
- ✅ Logs showing exactly what happened

### The Magic

> **The agent gets smarter every day** because it's reading its own updated instructions before each implementation run.
>
> Patterns discovered on Monday inform Tuesday's work.
> Gotchas hit on Wednesday are avoided on Thursday.

---

## Debugging

### Check if jobs are scheduled:
```bash
launchctl list | grep yourproject
```

### View logs:
```bash
tail -f ~/projects/your-project/logs/compound-review.log
tail -f ~/projects/your-project/logs/auto-compound.log
```

### Test manually:
```bash
launchctl start com.yourproject.daily-compound-review
```

---

## Going Further

Ideas to extend this:

- **Slack notifications** when PRs are created or jobs fail
- **Multiple priority tracks** — run different reports on different nights
- **Automatic PR merge** if CI passes and changes are small
- **Weekly summary** — have the agent write a changelog of everything it shipped

---

## The Goal

> A self-improving loop: **every unit of work makes future work easier.**
>
> Your AGENTS.md files become institutional memory.
> Your agent becomes an expert in your codebase.

---

## Source

- **Author:** [@ryancarson](https://x.com/ryancarson)
- **Date:** January 28, 2026
- **Google Doc:** [Full Article](https://docs.google.com/document/d/10y1aiYEDtGbdeishtU0_JIENZ8MtJwbpPFeQ-_CKabs)
