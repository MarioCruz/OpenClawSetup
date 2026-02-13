---
description: Search for OpenClaw CVEs and security advisories
allowed-tools: Bash(gh:*), Read, Grep, Glob, WebSearch, WebFetch
---

# Scan for OpenClaw CVEs and Security Advisories

## Step 1: Search for known CVEs

Search the web for OpenClaw vulnerabilities and security advisories:

Search for: "OpenClaw CVE" site:nvd.nist.gov OR site:cve.org OR site:github.com
Search for: "OpenClaw vulnerability" OR "openclaw security advisory" 2025 2026
Search for: "clawdbot CVE" OR "clawdbot vulnerability"
Search for: site:github.com openclaw security advisory

## Step 2: Check GitHub security advisories

!`gh api repos/anthropics/openclaw/security-advisories --jq '.[] | {ghsa_id, summary, severity, published_at, vulnerabilities}' 2>/dev/null || echo "No advisories endpoint or repo not found — check manually"`

!`gh api repos/anthropics/openclaw/releases --jq '.[:10] | .[] | {tag_name, name, published_at, body}' 2>/dev/null || echo "No releases endpoint — check manually"`

Also search for security-related issues:
!`gh search issues "CVE OR vulnerability OR security" --repo anthropics/openclaw --limit 20 --json number,title,state,createdAt 2>/dev/null || echo "Search unavailable — rely on web results"`

## Step 3: Check our current patch status

Review our documented CVE status:
@README.md

Look for the Post-Install Security Hardening section and current version requirements.

## Step 4: Cross-reference with NVD

For any CVEs found, verify details:
- Search NVD (nvd.nist.gov) for the CVE ID
- Check CVSS score and severity
- Check affected version ranges
- Check if a patch/fix is available

## Step 5: Check our installed version guidance

Our guide currently requires `>= 2026.1.29` for CVE-2026-25253. Verify if any new CVEs require a higher minimum version.

## Step 6: Provide report

Output a structured security report:

```
## OpenClaw CVE Security Report

**Scanned**: [current date/time]
**Our minimum version requirement**: >= 2026.1.29

### Known CVEs

| CVE ID | Severity | CVSS | Affected Versions | Fixed In | Description |
|--------|----------|------|-------------------|----------|-------------|
| CVE-2026-25253 | Critical | 9.8 | < 2026.1.29 | 2026.1.29 | 1-click RCE via browser pivot |
| [new CVEs...] | | | | | |

### New Findings Since Last Check
[List any CVEs not already documented in README.md]

### Action Required
- [ ] [List any version bumps needed in our guide]
- [ ] [List any new hardening steps to add]
- [ ] [List any configuration changes needed]

### Our Documentation Status
- CVE-2026-25253: ✅ Documented in step 23
- [New CVE]: ❌ Not yet documented — needs README update
```

If new CVEs are found that aren't in our README.md, flag them clearly and suggest specific documentation updates.
