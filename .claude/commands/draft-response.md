---
description: Draft a reply to a GitHub issue or PR comment
argument-hint: <issue-or-pr-number>
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Draft Response to #$1

## Step 1: Determine if this is an issue or PR

!`gh issue view $1 --json number,title,body,author,labels,comments,state 2>/dev/null && echo "TYPE:ISSUE"`
!`gh pr view $1 --json number,title,body,author,labels,comments,state,reviews 2>/dev/null && echo "TYPE:PR"`

## Step 2: Read the full conversation

Review all comments and context to understand:
- What the person is asking or proposing
- What has already been discussed
- The tone and technical level of the conversation
- Whether there are unresolved questions

## Step 3: Check project context

@README.md
@AGENT_SETUP.md

Determine if the issue/PR relates to content already in our docs, or if it's requesting something new.

## Step 4: Research if needed

If the issue references specific technical topics (CVEs, macOS features, OpenClaw config), do a quick web search to make sure the response is accurate.

## Step 5: Draft the response

Write a response that is:
- **Friendly and appreciative** — thank contributors for their time
- **Technically accurate** — reference specific sections/steps when relevant
- **Actionable** — clearly state what happens next (merging, requesting changes, closing, etc.)
- **Concise** — keep it short, no fluff

### For issues:
- Acknowledge the problem or suggestion
- Reference relevant guide sections if applicable
- State whether we'll address it and how
- If closing, explain why respectfully

### For PRs:
- Acknowledge the contribution
- Note specific things done well
- List any changes needed (if requesting changes)
- State merge intent

## Step 6: Output the draft

```
## Draft Response for #$1

**To**: @[author]
**Type**: [Issue / PR]
**Action**: [Will merge / Requesting changes / Closing / Needs discussion]

---

[The draft response text, ready to copy-paste into GitHub]

---

**Note**: Review this draft before posting. Edit tone/details as needed.
```

Provide the response as plain text (not wrapped in a code block) so it's easy to copy.
