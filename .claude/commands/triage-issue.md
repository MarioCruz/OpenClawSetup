---
description: Evaluate a GitHub issue and recommend action
argument-hint: <issue-number>
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Triage Issue #$1

## Step 1: Fetch issue details

Get the full issue information:
!`gh issue view $1 --json title,body,author,labels,state,comments,createdAt,updatedAt`

## Step 2: Understand project scope

This project is **OpenClawSetup** — a Mac Mini production deployment guide for OpenClaw. The scope covers:
- macOS server setup and hardening (static IP, firewall, SSH, sleep prevention)
- OpenClaw gateway installation and configuration
- Agent configuration (SOUL.md, AGENTS.md, HEARTBEAT.md, etc.)
- Security best practices (CVE patches, token rotation, localhost binding)
- SSH tunnel access for remote management

Review current documentation for overlap:
@README.md
@AGENT_SETUP.md

## Step 3: Evaluate the issue

### Relevance
- Is this within the OpenClawSetup project scope?
- Does it relate to Mac Mini deployment, OpenClaw config, or agent setup?
- Is this a macOS-specific concern or generic?

### Category
Classify as one of:
- **Security** — CVE, vulnerability, hardening gap
- **Bug** — Incorrect instructions, broken commands, wrong paths
- **Enhancement** — New section, improved instructions, additional tools
- **Question** — User needs help, clarification needed
- **Out of scope** — Not related to this project

### Priority
Rank based on category:
1. **Critical**: Security vulnerabilities, commands that could damage systems
2. **High**: Incorrect instructions that would cause setup failure
3. **Medium**: Missing steps, unclear instructions, enhancements
4. **Low**: Cosmetic fixes, nice-to-haves, questions

### Duplicates
Check if this issue is already addressed in README.md or AGENT_SETUP.md by searching for related keywords.

## Step 4: Web verification (if needed)

If the issue references specific CVEs, OpenClaw versions, macOS features, or tools, verify via web search.

## Step 5: Provide recommendation

Output a structured triage:

```
## Issue #$1 Triage Summary

**Title**: [issue title]
**Author**: [author]
**Created**: [date]

### Summary
[1-2 sentence description of what the issue is about]

### Category: [Security | Bug | Enhancement | Question | Out of scope]
### Priority: [Critical | High | Medium | Low]

### Already covered?
[Yes/No — if yes, reference the section in README.md or AGENT_SETUP.md]

### Actionability
[Can this be resolved with a documentation update? What would need to change?]

### Recommendation: [ACCEPT | NEEDS-INFO | WONTFIX | DUPLICATE]
[Brief justification and suggested next steps]
```
