---
name: insight-loop
description: >
  Weekly insight-to-execution loop that converts /insights recommendations into
  applied workflow changes. Enhances the HTML report with interactive checkboxes,
  lets users select recommendations, and applies them as CLAUDE.md edits, hook
  configs, memory updates, skill gap queues, and plugin toggles. Features
  cross-cycle learning with rejection suppression and auto-apply promotion.
  Use when the user says "insight loop", "apply insights", "insight cycle",
  or after the SessionStart reminder says a cycle is due.
license: Apache-2.0
metadata:
  author: Guilherme Petris
  version: "1.0.0"
  requires: ["insight-executor.mjs"]
  composable_with: ["/insights"]
---

# Insight-to-Execution Loop

## Overview

Convert `/insights` recommendations into applied workflow changes. Instead of reading a report and manually editing files, select what you want from the report and let this skill apply it.

**Core principle:** Insight without action is incomplete. Every recommendation gets a disposition: apply, defer, or reject.

```
/insight-loop                                                    -- enhance report, prompt for selections
/insight-loop --apply AC-001,AC-003 --auto-rules memory_update   -- from HTML clipboard command
/insight-loop --dry-run                                          -- preview changes without applying
/insight-loop --auto-only                                        -- only process auto-apply categories
```

## Prerequisites

- Run `/insights` first to generate the analysis report at `~/.claude/usage-data/report.html`
- `insight-executor.mjs` script at `~/.claude/hud/insight-executor.mjs` (handles data extraction, history, and report enhancement)

## When to Use

- After running `/insights` to act on the recommendations
- When the SessionStart hook says "Insight cycle due"
- Weekly cadence: 7+ days since last cycle triggers a reminder
- When the user says "insight loop", "apply insights", "insight cycle", "run insight loop"

## When NOT to Use

- User just wants to see insights without applying -- use `/insights` directly
- User wants to manually edit CLAUDE.md or settings.json -- do it directly
- User wants to create a new skill -- use `/skill-creator`

<Execution_Flow>

## Step 1: Enhance Report and Persist Data (idempotent)

```bash
node ~/.claude/hud/insight-executor.mjs --enhance
```

If `report.html` doesn't exist: "No insights report found. Run `/insights` first to generate the analysis, then run `/insight-loop` to act on the recommendations." **Stop.**

This injects interactive checkboxes into the HTML report and writes `~/.claude/usage-data/insights-data.json` with structured candidate data extracted from the report.

## Step 2: Determine Selection Mode

Parse `{{ARGUMENTS}}`:

- If `--apply` present: user pasted the clipboard command from the HTML report. Extract the comma-separated IDs and any `--auto-rules` categories. Proceed to Step 3.
- If `--auto-only`: proceed to Step 3 with no user selections (auto-apply rules from history only).
- If `--dry-run`: proceed to Step 3, but use Read instead of Edit in Steps 6-7.
- If neither `--apply` nor `--auto-only`: prompt the user:
  > "Report ready. Open it in your browser, select recommendations, click 'Copy Apply Command', and paste the command here."
  > `file://~/.claude/usage-data/report.html`
  **Stop.** Wait for user to paste the command.

## Step 3: Extract Candidates

```bash
node ~/.claude/hud/insight-executor.mjs --extract --apply {IDs} --auto-rules {rules}
```

Read the JSON output. Contains four arrays: `auto_apply[]`, `user_selected[]`, `filtered_out[]`, `not_selected[]`.

If zero candidates in both `auto_apply` and `user_selected` after filtering: "All recommendations were either filtered (previously rejected) or already applied. Run `/insights` for a fresh analysis." **Stop.**

## Step 4: Check for Stale Data

Read `meta.generated_at` from extract output. If older than 14 days: warn "Insights data is {N} days old. Consider running `/insights` again for fresh data. Proceeding with current recommendations."

## Step 5: Backup settings.json (conditional)

If ANY candidate has `action_type` of `hook_config` or `plugin_toggle`:

```bash
cp ~/.claude/settings.json ~/.claude/settings.json.backup
```

## Step 6: Apply Auto-Apply Candidates

For each item in `auto_apply[]`:
- Execute based on `action_type` (see Action Execution Table below)
- Collect into applied list
- These are silent -- applied without asking

## Step 7: Apply User-Selected Candidates

For each item in `user_selected[]`:

**Deduplication check:** Read the target file and target section. Check if the exact `content` string already exists as a substring. If found: skip, note "Already present in {target_section}."

**Conflict check:** If another candidate in this cycle targets the same `target_file + target_section` with a non-append action (`plugin_toggle`, `agent_routing`): flag as conflict, present both to user, apply only the confirmed one.

Execute the change. Collect into applied list.

## Step 8: Present Report Inline

```
## Insight Loop -- Cycle {date}

### Auto-Applied ({N} changes)
- [AC-002] memory_update: {action_title}
  -> {target_file}

### Applied by Selection ({N} changes)
- [AC-001] claude_md_edit: {action_title}
  -> {target_file} :: {target_section}

- [AC-003] hook_config: {action_title}
  -> {target_file} :: {target_section}
  (settings.json backed up to settings.json.backup)

### Filtered Out ({N} skipped)
- [AC-007] "{description}" -- rejected twice in prior cycles

### Not Selected ({N} available in report)
- [AC-004] "{action_title}"
- [AC-006] "{action_title}"

Anything to revert or adjust?
```

## Step 9: Handle User Response

- "looks good" / no response: proceed to Step 10
- "revert AC-003": undo that specific change (read file, remove the added content), move ID to rejected. For settings.json changes: restore from `settings.json.backup`.
- "revert all": undo everything applied this cycle. For settings.json: restore from backup.
- General adjustment: apply as directed

## Step 10: Record Decisions

```bash
echo '{"cycle_date":"{date}","applied":[...],"auto_applied":[...],"rejected":[...],"deferred":[...],"filtered":[...],"auto_apply_rules":{...}}' | node ~/.claude/hud/insight-executor.mjs --record
```

Build the decisions JSON from what was applied, rejected (reverted), deferred (not selected), and filtered. Include `auto_apply_rules` from the `--auto-rules` argument if present (these override history).

## Step 11: Check for Auto-Apply Promotion

Read `insight-history.json`. If any `action_type` (except `hook_config`) has been accepted in 3 consecutive cycles without rejection: suggest promotion.

> "You've accepted every `claude_md_edit` recommendation for 3 consecutive cycles. Want to auto-apply these going forward?"

- User approves: update `auto_apply_rules` in history via `--record`
- User declines: record decline in `promotion_cooldowns` (4-cycle cooldown before re-suggesting)

**`hook_config` is never eligible for auto-apply promotion** due to the risk of corrupting settings.json. It always requires explicit user selection.

</Execution_Flow>

<Action_Execution>

## Action Execution Table

| action_type | How to Apply | Auto-Apply Eligible | Reversibility |
|---|---|---|---|
| `claude_md_edit` | Read target_file, find target_section, append content with Edit tool. If section doesn't exist, create it. | Yes (via promotion) | Remove the added lines |
| `hook_config` | Backup settings.json first. Read settings.json, add hook entry to appropriate event array. Include smart guards (check for tsconfig/pyproject before running language-specific hooks). Validate resulting JSON before writing. | **Never** | Restore from settings.json.backup |
| `memory_update` | Write or append to target memory file. Update MEMORY.md index if new file created. | Yes (default rule) | Remove the memory file or entry |
| `skill_gap_queue` | Run `node ~/.claude/hud/skill-tracker.mjs --annotate "{pattern}" "{category}"` | Yes (default rule) | Remove from skill-gaps.json |
| `plugin_toggle` | Backup settings.json first. Read settings.json, set `enabledPlugins[plugin_name]` to true/false. Validate JSON before writing. | Yes (via promotion) | Restore from backup or toggle back |
| `agent_routing` | Read CLAUDE.md, find `<model_routing>` or `<agent_catalog>`, edit the routing rule. | Yes (via promotion) | Revert the edit |

### Safety Rules

- **Always backup settings.json** before any `hook_config` or `plugin_toggle` action
- **Always validate JSON** after modifying settings.json -- if invalid, restore from backup immediately
- **Never auto-apply `hook_config`** -- a malformed hook breaks Claude Code startup
- **Deduplication is exact substring match** -- errs on the side of applying rather than false-positive skipping
- **Conflict detection for replacement actions only** -- `claude_md_edit`, `memory_update`, `skill_gap_queue` are additive (appends), no conflict possible. `plugin_toggle` and `agent_routing` are replacements and can conflict.

</Action_Execution>

<Learning_Rules>

## Cross-Cycle Learning

### Suppression

A recommendation rejected 2+ times across different cycles gets `suppressed: true` in the rejection tracker (keyed by structural identity: `action_type|target_file|target_section`). The `--extract` script filters it out permanently. It never reappears unless the user runs `node ~/.claude/hud/insight-executor.mjs --reset`.

### Auto-Apply Promotion

When the same `action_type` (except `hook_config`) is accepted in 3 consecutive cycles without rejection, suggest promoting it to auto-apply. Decline triggers a 4-cycle cooldown.

### Auto-Apply Rule Precedence

When `--auto-rules` is present in the command (from HTML toggles), those rules override `insight-history.json`. When absent (e.g., `/insight-loop --auto-only`), history rules are used. Most recent user intent always wins.

</Learning_Rules>

<Edge_Cases>

## Edge Cases

| Scenario | Handling |
|---|---|
| No `/insights` report exists | "No insights report found. Run `/insights` first." Stop. |
| No `insights-data.json` exists | Run `--enhance` first (idempotent). If still fails: "Could not parse insights report." |
| Report is stale (14+ days) | Warn but proceed |
| Target file already has the content | Exact substring match -- skip, report "Already present" |
| HTML report format changes | `--enhance` uses defensive per-selector parsing. Missing selectors skip that type, not fatal. |
| Two candidates conflict on same target | Present both to user, apply only confirmed one |
| Reverting a prior cycle's change | Current-cycle: skill removes added content. Prior-cycle: skill reads section, user directs removal. |
| First run (no history) | `--check-due` prints bootstrap message. `--extract` creates default history. |

</Edge_Cases>

<Failure_Modes>

## Failure Modes

| Failure | Detection | Mitigation |
|---|---|---|
| `--enhance` can't parse report HTML | All CSS selectors fail | Fallback message, direct user to re-run `/insights` |
| settings.json corrupted by hook_config | JSON validation fails after edit | Restore from `settings.json.backup` immediately |
| Applied change breaks something | User reports | Current-cycle: revert directly. Settings: restore from backup. ID marked rejected. |
| Script not found / Node error | Bash exit code != 0 | Report error, print expected script path |
| History file corrupted | JSON parse error | Backup existing to `.backup`, write fresh default |
| Auto-apply applies unwanted change | User sees in inline report | User says "revert", skill undoes, user can disable auto-apply rule |
| Clipboard paste doesn't work | User reports | Print the full command as fallback text |
| Two candidates conflict | Detected in Step 7 | Present both, apply only confirmed one |

</Failure_Modes>

<Dry_Run>

## Dry Run Mode

`/insight-loop --dry-run` runs Steps 1-4, then for Steps 6-7 uses Read instead of Edit. Shows what WOULD be applied with exact content previews, but modifies no files. Useful for previewing before committing to changes.

</Dry_Run>
