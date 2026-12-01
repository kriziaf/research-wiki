---
name: eod
description: End-of-day recap of today's activities with token usage tracking
---

# End of Day Recap

When invoked, generate a comprehensive summary of today's work across your entire account.

## What to do

1. **Check token usage** — read `~/.claude/token-log.json` and show today's entries
   - Parse JSON to find entries with today's date
   - Sum input and output tokens per session
   - Show session name, token counts, and daily total
   - If `~/.claude/daily-tokens.txt` exists instead (simpler `input,output` per line format), use that

2. **Scan git repos** — find all repos under the configured scan paths (default: `~/Documents`; see Configuration) and list today's commits
   - Search for `.git` directories
   - Run `git log --oneline --since="today" --until="tomorrow"` in each
   - Group commits by repo/project name
   - Flag any project with uncommitted changes (via `git status`)
   - Skip repos with no activity

3. **Format output** as markdown:
   ```
   ## End of Day Recap — [Today's Date]

   **Token usage:**
   - [session name]: [total] tokens (↑input, ↓output)
   - **Total: [X] tokens** (input, output)

   **Activity by project:**
   ### [repo-name]
   - [commit-hash] [commit message]

   **Summary:**
   [Consolidated summary of what was accomplished today across all projects]
   ```

4. **Optional additions:**
   - Show token budget usage % if `.claude/settings.json` has `eod.tokenTracking.dailyBudget`
   - Compare today's tokens to 7-day average
   - Organize activity by domain (code, docs, wiki, config, etc.) when a project's commits span multiple kinds of work

## Implementation

Use Bash to query git and parse the token log JSON file. Display results in markdown format suitable for pasting into a log or sharing in standup.

## Scope

Scans:
- All git repositories under the configured `scanPaths` (default `~/Documents`)
- Recently modified files (last 24 hours), where detectable
- Active Claude Code sessions

## Usage

Type `/eod` at any time to get a comprehensive recap of today's work across all your projects. Useful for:
- End-of-day standup
- Daily logging and retrospectives
- Before context switching between projects
- Weekly reviews (run `/eod` repeatedly and look for trends)

## Example output

```
## End of Day Recap — Oct 28, 2026

**Token usage:**
- Research Wiki: 57,000 tokens (45k input, 12k output)
- Total today: 57,000 tokens
- Daily avg (7d): 48,500 tokens
- Budget: 100,000/day (57% used)

**Activity by project:**

### research-wiki
- f99ffad Ingest Tools for Conviviality (Ivan Illich, 1973)
- Created 10 wiki pages (8 concepts, 2 entities)
- Updated: data/ingest-log.js, data/wiki-index.js

### other-repo (if active)
- [commits and changes listed]

**Summary:**
[Consolidated summary of what was accomplished today across all projects]
```

## Token Tracking

`/eod` can track daily token usage (input + output) across Claude sessions.

### How to log tokens

At the end of a session, record the token count in `~/.claude/token-log.json`:
```bash
echo '{"date": "2026-10-28", "session": "research-wiki-ingest", "input": 45000, "output": 12000}' >> ~/.claude/token-log.json
```

Or use the simpler format:
```bash
# Quick log: just input and output tokens
echo "45000,12000" >> ~/.claude/daily-tokens.txt
```

## Configuration

In `settings.json`:
```json
{
  "eod": {
    "scanPaths": [
      "~/Documents",
      "~/Projects",
      "~/workspace"
    ],
    "tokenTracking": {
      "enabled": true,
      "logPath": "~/.claude/token-log.json",
      "dailyBudget": 100000,
      "trackBySession": true
    }
  }
}
```
