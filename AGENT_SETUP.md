# OpenClaw Agent Configuration Guide

> This guide covers configuring the OpenClaw **agent** -- its identity, memory, autonomy, and recurring tasks. For Mac Mini server setup (install, security, networking), see [README.md](README.md).

---

## 1. Core Configuration Files

OpenClaw agents need these files in their workspace to function as autonomous operators rather than passive tools:

| File | Purpose | Loaded When |
|------|---------|-------------|
| `AGENTS.md` | Operating manual: boot sequence, safety rules, memory architecture | Every session |
| `SOUL.md` | Identity: personality, communication style, autonomy level | Every session |
| `USER.md` | Operator profile: timezone, preferences, projects | Every session |
| `HEARTBEAT.md` | Recurring checks and escalation rules | Heartbeat cycles |
| `TOOLS.md` | Tool quirks, workarounds, site-specific notes | On demand |
| `MEMORY.md` | Long-term institutional knowledge | Main sessions |

---

## 2. Memory Architecture

Create this directory structure in your workspace:

```bash
mkdir -p memory/{core,episodic,semantic,procedural,snapshots}
```

```
memory/
├── core/              # Identity + goals (always loaded)
├── episodic/          # Daily logs: YYYY-MM-DD.md
├── semantic/          # Knowledge base (loaded on demand)
├── procedural/        # Workflows (loaded on demand)
├── snapshots/         # Compression backups of old logs
├── blocked-tasks.md   # Tasks that are stuck
└── heartbeat-state.json
```

**Tiered loading prevents context overload:**
- **Core**: Always loaded -- identity, current goals
- **Episodic**: Today + yesterday only
- **Semantic/Procedural**: Loaded on demand when relevant
- **Snapshots**: Old episodic logs compressed into weekly summaries

---

## 3. AGENTS.md (Operating Manual)

This is the most important file. It defines the boot sequence and safety boundaries.

### Boot Sequence

The agent performs this every session:
1. Read `SOUL.md`
2. Read `USER.md`
3. Read today's + yesterday's episodic memory
4. Load `MEMORY.md` for main sessions
5. Write 1-3 session goals before starting work

### Three-Tier Autonomy Model

Define what the agent can do without asking:

**Safe to do freely:**
- Read files, explore workspace, organize
- Web searches, calendar checks
- Work within the workspace directory

**Ask first:**
- Sending emails/DMs with high impact
- Spending real money beyond experiment budget
- Hard-to-reverse changes (deleting repos, modifying production)

**Just do it (don't ask):**
- Execute user-requested tasks
- Cleanup, research, small experiments
- Internal prototypes and drafts

---

## 4. SOUL.md (Identity File)

Defines the agent's personality and communication style. Without this, the agent defaults to generic corporate responses.

Key elements to include:
- **Personality traits**: Direct, concise, opinionated, etc.
- **Communication style**: How to write emails, messages, reports
- **Values**: What to prioritize (action over discussion, shipping over perfecting)
- **Boundaries**: What it should never do
- **Autonomy guidance**: "Default to action over hesitation, especially for prototypes, drafts, and organizational work"

---

## 5. USER.md (Operator Profile)

Tell the agent about you:
- **Timezone** and working hours
- **Communication preferences** (Slack, email, etc.)
- **Current projects** and priorities
- **Explicit preferences** (e.g., "prefer action over discussion", "send daily summaries")
- **Don'ts** (e.g., email restrictions, scheduling rules)

---

## 6. TOOLS.md (Tool Notes)

The agent's own reference for tool-specific quirks:
- API workarounds and rate limits
- Site-specific browser automation tips
- Known issues with specific services
- Optimization notes

Example entries:
```
- DraftJS typing: use `slowly: true` with ~75 char chunks
- Resend API: max 100 emails/day on free tier
- Reddit: value-first posts only, no direct promotion
```

---

## 7. HEARTBEAT.md (Recurring Checks)

Heartbeats are lightweight checks that run every 15 minutes to keep the agent aware of priorities.

### Structure

**Quick checks (every heartbeat):**
- TASKS.md for new/changed items
- blocked-tasks.md for stalled work
- Service health (is the gateway up?)
- heartbeat-state.json for rotation tracking

**Daily checks (rotated):**
- Email inbox
- Calendar
- Social media mentions
- Sales/analytics
- Scheduled tasks

### State Tracking

`heartbeat-state.json` tracks which daily check was last performed:
```json
{
  "lastDailyCheck": "email",
  "lastCheckTimes": {
    "email": "2026-02-08T18:00:00Z",
    "calendar": "2026-02-08T14:30:00Z",
    "twitter": "2026-02-08T16:00:00Z",
    "sales": "2026-02-08T17:45:00Z"
  }
}
```

### Escalation Rules

Define what triggers immediate alerts:
- Sales events or complaints
- Security alerts
- Critical service failures
- Quiet hours: Only escalate truly urgent items (e.g., 23:00-08:00)

### Design Principles

- Keep heartbeats **cheap** (under 30 seconds, minimal tokens)
- **Detect** problems, don't fix them (escalate to main session)
- **Rotate** through categories to avoid checking the same thing repeatedly
- Use **Flash model** for cost efficiency

---

## 8. Skills (Reusable Workflows)

Skills are markdown instruction files in `~/.clawdbot/skills/`:

### Skill Template

```markdown
# Skill: [name]

## Purpose
What this skill accomplishes.

## Inputs
- param1: description (required)
- param2: description (optional)

## Steps
1. First action
2. Second action
3. Output result

## Output Format
File location and format specification.
```

### Quality Attributes

- Tool-agnostic (use built-in tools unless there's a strong reason otherwise)
- Graceful failure handling with fallback instructions
- Consistent, specified output format
- Single, well-scoped purpose

---

## 9. Model Selection

### By Task Type

| Task | Model Tier | Examples |
|------|-----------|----------|
| Simple/routine | Flash (Gemini Flash, Haiku) | File ops, formatting, searches |
| Standard work | Mid-tier (Sonnet, GPT-4o) | Code, content, analysis |
| Complex reasoning | Frontier (Opus, GPT-o3) | Architecture, novel problems |

### Allocation Strategy

- **Main sessions**: Best model affordable (Opus/Pro)
- **Sub-agents**: Flash or Sonnet (speed + cost)
- **Heartbeats**: Flash only (cheap, frequent)

### Anti-Patterns

- Using Opus for everything (budget burnout)
- Using Flash for complex reasoning (quality suffers)
- Switching models mid-session (context breaks)
- Ignoring API rate limits across tools

---

## 10. Cron Jobs (Scheduled Tasks)

For periodic tasks on your Mac Mini, use either `cron` or `launchd`.

### Cron Template

```bash
# Every 15 minutes - heartbeat
*/15 * * * * /opt/openclaw/scripts/heartbeat.sh >> /opt/openclaw/logs/heartbeat.log 2>&1

# Daily at 7am - morning summary
0 7 * * * /opt/openclaw/scripts/morning.sh >> /opt/openclaw/logs/morning.log 2>&1
```

### Best Practices

- **Always** use absolute paths (cron doesn't inherit shell environment)
- **Always** redirect output with `>> logfile 2>&1`
- One job = one purpose
- Test commands manually before adding to crontab
- Use wrapper shell scripts instead of complex inline commands

### macOS launchd Alternative

For continuously-running services (not periodic tasks), use launchd plist files in `~/Library/LaunchAgents/`. See [README.md](README.md) step 17 for the gateway LaunchAgent setup.

---

## 11. Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Agent inactive without prompting | No heartbeat configured | Set up HEARTBEAT.md with quick checks |
| Constant permission requests | No autonomy tiers defined | Add three-tier system to AGENTS.md |
| Memory loss between sessions | No memory architecture | Create tiered memory directory structure |
| Generic corporate responses | No SOUL.md personality | Create specific SOUL.md with traits and style |
| Context window overflow | Loading too much memory | Use tiered loading (core + today/yesterday only) |
| Expensive heartbeats | Wrong model or too complex | Switch to Flash, keep under 30 seconds |
| Silent cron failures | Relative paths or no logging | Use absolute paths + `>> log 2>&1` |
| `controlToken` crashes gateway | Invalid config key | Use env var `CLAWDBOT_BROWSER_CONTROL_TOKEN` instead |

---

## 12. 30-Minute Quickstart

| Step | Task | Time |
|------|------|------|
| 1 | Create `AGENTS.md` with boot sequence and autonomy tiers | 5 min |
| 2 | Create `SOUL.md` with personality and boundaries | 5 min |
| 3 | Create `USER.md` with your profile and preferences | 3 min |
| 4 | Create `memory/` directory structure | 2 min |
| 5 | Create `HEARTBEAT.md` with 3 quick checks | 5 min |
| 6 | Create `TOOLS.md` documenting installed tools | 5 min |
| 7 | Create first episodic daily log in `memory/episodic/` | 5 min |

After this, the agent has identity, memory, and awareness. Everything else is optimization.

---

## References

- Server setup (install, security, networking): [README.md](README.md)
- Original guide source: [jarvis.rhds.dev/guide](https://jarvis.rhds.dev/guide/)
