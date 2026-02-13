---
description: Review a GitHub PR and recommend merge/change/close
argument-hint: <pr-number>
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Review PR #$1

## Step 1: Fetch PR details

Get the full PR information:
!`gh pr view $1 --json title,body,author,labels,state,additions,deletions,changedFiles,comments,reviews,baseRefName,headRefName`

Get the diff:
!`gh pr diff $1`

## Step 2: Understand project context

This project is **OpenClawSetup** — a Mac Mini production deployment guide for OpenClaw (self-hosted AI agent gateway). Review the PR against the project's documentation:

@README.md
@AGENT_SETUP.md

## Step 3: Evaluate the PR

Analyze the PR against these criteria:

### Relevance
- Does this PR relate to Mac Mini OpenClaw setup, security hardening, agent configuration, or deployment?
- Does it stay within the project scope (macOS server setup, not Windows/Linux)?

### Quality
- Is the documentation accurate and well-written?
- Are commands/steps correct for macOS?
- Are there typos, formatting issues, or unclear instructions?

### Security
- Do any changes weaken security (e.g., opening ports, removing hardening steps)?
- If security-related, verify CVEs or vulnerabilities mentioned via web search
- Does it maintain the localhost-binding + SSH tunnel approach?

### Completeness
- Does the PR include all necessary changes (no half-finished sections)?
- Are step numbers consistent?
- Do cross-references still work?

## Step 4: Web verification (if needed)

If the PR references specific tools, CVEs, software versions, or configuration options, search the web to verify accuracy.

## Step 5: Provide recommendation

Output a structured review:

```
## PR #$1 Review Summary

**Title**: [PR title]
**Author**: [author]
**Changes**: [+additions / -deletions across N files]

### What it does
[1-2 sentence summary]

### Alignment with project
[Does it fit the project scope and goals?]

### Issues found
- [List any problems, or "None"]

### Security impact
[Any security implications, or "No security impact"]

### Recommendation: [MERGE | REQUEST CHANGES | CLOSE]
[Brief justification]
```
