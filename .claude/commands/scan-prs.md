---
description: Scan all open PRs and provide a prioritized summary
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Scan All Open PRs

## Step 1: Fetch all open PRs

!`gh pr list --state open --json number,title,author,labels,createdAt,additions,deletions,changedFiles --limit 50`

If there are no open PRs, report that and stop.

## Step 2: Understand project context

This project is **OpenClawSetup** — a Mac Mini production deployment guide for OpenClaw (self-hosted AI agent gateway). PRs should relate to:
- macOS server setup and hardening
- OpenClaw installation and configuration
- Agent configuration and memory architecture
- Security best practices
- Documentation improvements

@README.md
@AGENT_SETUP.md

## Step 3: Quick-review each PR

For each open PR, fetch its diff and evaluate:
!`gh pr list --state open --json number -q '.[].number'`

For each PR number, get a quick view:
- What does it change?
- Is it within project scope?
- Any obvious security concerns?
- Size and complexity

## Step 4: Build prioritized summary

Output a table sorted by priority (security fixes first, then bugs, then enhancements):

```
## Open PR Dashboard — OpenClawSetup

**Total open PRs**: [count]
**Last scanned**: [current date/time]

| # | Title | Author | Changes | Priority | Recommendation |
|---|-------|--------|---------|----------|----------------|
| [num] | [title] | [author] | +X/-Y | [Critical/High/Medium/Low] | [Merge/Review/Close] |

### Quick Takes

**PR #X — [title]**
[1 sentence summary and recommendation]

**PR #Y — [title]**
[1 sentence summary and recommendation]

### Action Items
1. [Most urgent PR to handle first]
2. [Second priority]
3. [etc.]
```
