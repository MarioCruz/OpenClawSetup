---
description: Scan all open issues and provide a prioritized summary
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Scan All Open Issues

## Step 1: Fetch all open issues

!`gh issue list --state open --json number,title,author,labels,createdAt,updatedAt,comments --limit 50`

If there are no open issues, report that and stop.

## Step 2: Understand project scope

This project is **OpenClawSetup** — a Mac Mini production deployment guide for OpenClaw (self-hosted AI agent gateway). Issues should relate to:
- macOS server setup and hardening
- OpenClaw installation and configuration
- Agent configuration and memory architecture
- Security best practices
- Documentation clarity and completeness

@README.md
@AGENT_SETUP.md

## Step 3: Triage each issue

For each open issue, evaluate:
- **Category**: Security / Bug / Enhancement / Question / Out of scope
- **Priority**: Critical / High / Medium / Low
- **Actionability**: Can it be resolved with a doc update?
- **Duplicates**: Already covered in existing docs?

## Step 4: Build prioritized summary

Output a table sorted by priority:

```
## Open Issues Dashboard — OpenClawSetup

**Total open issues**: [count]
**Last scanned**: [current date/time]

| # | Title | Author | Category | Priority | Recommendation |
|---|-------|--------|----------|----------|----------------|
| [num] | [title] | [author] | [category] | [priority] | [Accept/Needs-info/Wontfix/Duplicate] |

### Quick Takes

**Issue #X — [title]**
[1 sentence summary and recommendation]

**Issue #Y — [title]**
[1 sentence summary and recommendation]

### Action Items
1. [Most urgent issue to address first]
2. [Second priority]
3. [etc.]

### Out of Scope
[List any issues that don't belong in this project, with brief explanation]
```
