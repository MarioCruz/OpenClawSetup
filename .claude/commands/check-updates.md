---
description: Check for new OpenClaw releases and flag guide updates needed
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Check for OpenClaw Updates

## Step 1: Get current version requirement from our guide

@README.md

Find the minimum version we currently require (look for version numbers in the verification checklist and security hardening sections).

## Step 2: Check latest OpenClaw releases

Search for the latest OpenClaw releases and changelogs:

!`gh api repos/anthropics/openclaw/releases --jq '.[:10] | .[] | {tag_name, name, published_at, body}' 2>/dev/null || echo "Releases endpoint unavailable — falling back to web search"`

Also search the web for recent OpenClaw releases:
Search for: "OpenClaw release" OR "openclaw changelog" 2026
Search for: site:github.com openclaw releases

## Step 3: Check for breaking changes

For each release newer than our documented minimum version, look for:
- **Breaking changes** that would invalidate our guide's commands
- **New CLI flags** or changed command syntax
- **New configuration options** added to `openclaw.json`
- **Deprecated features** we still reference
- **New security patches** not yet in our hardening section
- **New onboarding wizard options** not documented in step 16

## Step 4: Check Node.js compatibility

Search for: OpenClaw Node.js version requirement 2026

Verify our guide's Node.js version (v22.x.x) is still correct.

## Step 5: Provide update report

```
## OpenClaw Update Report

**Scanned**: [current date/time]
**Our documented minimum**: >= [version from README]
**Latest release**: [version] ([date])

### New Releases Since Our Guide

| Version | Date | Key Changes |
|---------|------|-------------|
| [ver] | [date] | [summary] |

### Guide Updates Needed

| Section | What Changed | Action Required |
|---------|-------------|-----------------|
| [step #] | [what's outdated] | [what to update] |

### Breaking Changes
[List any breaking changes that would cause our guide to fail, or "None"]

### New Features Worth Documenting
[List any new features users would benefit from, or "None"]

### Recommendation
- [ ] [Specific update actions, ordered by priority]
```
