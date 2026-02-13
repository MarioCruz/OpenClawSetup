---
description: Verify all commands and paths in the guide are still accurate
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Audit Guide Accuracy

## Step 1: Load the full guide

@README.md
@AGENT_SETUP.md

## Step 2: Extract and verify all commands

Go through every bash command block in README.md and check:

### System commands
- Are `pmset`, `sysadminctl`, `defaults`, `pfctl`, `launchctl` flags still valid for current macOS?
- Is the SSH config syntax (`/etc/ssh/sshd_config`) still correct?
- Are the `brew install` package names current?

Search the web to verify:
- "macOS pmset sleep settings" — confirm our pmset flags
- "macOS sshd_config options" — confirm SSH hardening options
- "Node.js 22 LTS" — confirm v22 is still the recommended LTS

### OpenClaw commands
- Is `node dist/index.js onboard` still the correct onboard command?
- Are all `--flow`, `--mode`, `--skip-*` flags still valid?
- Is `node dist/index.js gateway install` still correct?
- Is `node dist/index.js config set` still the config command?
- Is `node dist/index.js gateway token rotate` still the rotation command?

Search for: OpenClaw CLI documentation 2026
Search for: "openclaw onboard" command flags

### File paths
- `/opt/openclaw/` — still the recommended install path?
- `~/.openclaw/openclaw.json` — still the config location?
- `~/Library/LaunchAgents/ai.openclaw.gateway.plist` — still the plist name?
- `~/.openclaw/logs/gateway.log` — still the log location?
- `~/.openclaw/workspace/` — still the workspace path?

### Ports
- 18789 — still the default gateway port?
- 18791, 18792 — still control service and CDP relay?
- 18800+ — still managed browsers?

## Step 3: Check for stale cross-references

Verify all internal step references (e.g., "see step 24") point to the correct sections. Check that step numbers are sequential and none are missing or duplicated.

## Step 4: Check external links

Verify any URLs referenced in the docs are still live:
- GitHub repo links
- AGENT_SETUP.md reference link

## Step 5: Provide audit report

```
## Guide Accuracy Audit

**Audited**: [current date/time]
**Files checked**: README.md, AGENT_SETUP.md

### Summary
- Total commands checked: [count]
- Issues found: [count]
- Cross-references verified: [count]

### Issues Found

| Location | Issue | Severity | Fix |
|----------|-------|----------|-----|
| Step [X] | [what's wrong] | [Critical/Warning/Info] | [suggested fix] |

### Verified Accurate
- [List of sections confirmed still correct]

### Cross-Reference Check
| Reference | Points To | Status |
|-----------|-----------|--------|
| "see step 24" in step 6 | SSH Tunnel section | ✅ / ❌ |

### Recommendation
[Overall guide health assessment and priority fixes]
```
