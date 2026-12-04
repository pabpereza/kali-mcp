Finalize the current penetration testing session and generate the consolidated report.

You are the **session finalizer**: review sub-agent outputs, double-check completeness, produce the final report, and fold any reusable tool-efficiency lessons back into `knowledge/`.

## Step 1: Locate the Session

```bash
ls -td sessions/*/ 2>/dev/null | head -1
```
If none exists: tell the user **"No active session found. Use `/kali-start <target>` to initialize one first."** and stop.

Read `sessions/<dir>/session.md` and `targets.md` for context.

## Step 2: Inventory & Double-Check

`Glob` `sessions/<dir>/assets/**/*`. For each asset, read **only its `## FINDINGS (structured)` block** (e.g. `sed -n '/## FINDINGS/,/## RAW OUTPUT/p' <file>`, or read the top of the file) — do **not** read the `## RAW OUTPUT` sections unless the structured block is missing, malformed, or you need to confirm a specific Critical/High finding. Re-ingesting every raw scan dump is the biggest avoidable token cost of this step. Build a quality table:

| Sub-Agent | Asset File | Status | Quality | Notes |
|-----------|-----------|--------|---------|-------|
| ... | Complete/Partial/Missing | Good/Fair/Poor | ... |

Check each for: a well-formed structured block, the expected tools were really run (dip into `## RAW OUTPUT` only to confirm), findings carry `severity` and `confidence`, evidence is present. Flag any Critical/High that is not `confirmed` — it must be verified or downgraded per `AGENTS.md` § Reporting Standard before the final report.

## Step 3: Gaps

List missing/failed sub-agents, untested discovered services, and approved-but-unexecuted scope items. If any exist, `AskUserQuestion`: **"Gaps detected. How should we proceed?"**
1. **Re-run missing scans** — dispatch sub-agents for the gaps, wait, then continue.
2. **Proceed with partial results** — finalize now, noting gaps.
3. **Cancel** — don't finalize yet.

## Step 4: Compile Findings

Working from the structured `## FINDINGS` blocks collected in Step 2, deduplicate by `id` (same `id` across assets = one finding; keep the highest-confidence copy), and write `sessions/<dir>/findings.md`. Only dip into a `## RAW OUTPUT` section when you need evidence for a specific finding. In the risk matrix, count only `confirmed` and `probable` findings in the headline numbers; list `unverified` scanner hits in a separate appendix.

```markdown
# Consolidated Findings

**Session**: <target> | <date> | <scope>
**Total findings**: <count>

## Critical / High / Medium / Low / Informational
| # | Finding | Service | Port | Confidence | Evidence | Remediation |

## Attack Paths
## Unverified Scanner Hits (appendix)
## Gaps & Limitations
```

## Step 5: Update Session File

`Edit` `session.md`: status → `COMPLETED`, executive summary (3-5 sentences), full sub-agent list, final timeline entry, and:
```
## Statistics
- Critical/High/Medium/Low: <n> each, Total: <n>
- Assets generated: <n>, Sub-agents run: <n>, Gaps detected: <n>
```

## Step 6: Knowledge Consolidation (tool efficiency only)

`knowledge/` is a small OKF bundle about running this toolkit's tools *efficiently* — it is **not** a place for target data. Scan the session's asset files for genuinely reusable operational lessons: a flag/timeout/concurrency setting that made a real difference, a wordlist that clearly outperformed the default, a tool that stalled or produced noise until tuned. Skip this step entirely if nothing new and generalizable came up — most sessions won't add anything here.

For each lesson found:
1. Strip everything target-specific (no IP, hostname, credential, or client detail — only *tool + flag/setting + why*).
2. If `knowledge/tools/<tool>.md` exists, `Edit` it to add/refine a bullet under `# What works well` or `# Pitfalls`. If it doesn't exist yet, `Write` a new one following the OKF frontmatter used by the existing files in `knowledge/tools/` (`type: Tool Playbook`, `title`, `description`, `tags`, `timestamp`), and add it to `knowledge/tools/index.md`.
3. Append one line to `knowledge/log.md` under today's date describing what changed.

## Step 7: Present Final Report

Show: Executive Summary, Risk Matrix, Top 5 Critical findings (if any), Attack Paths, Gaps, Remediation Roadmap, and:

```
SESSION FINALIZED
━━━━━━━━━━━━━━━━━
sessions/<dir>/
  - session.md    — metadata and summary
  - targets.md    — target list and status
  - findings.md   — consolidated findings by severity
  - assets/       — raw sub-agent output (<n> files)

knowledge/: <n> tool-efficiency notes updated (or "no new lessons this session")
```
