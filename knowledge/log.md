# Knowledge Base Update Log

## 2026-12-04
* **Precision & token-efficiency pass** (process/knowledge, not from a single engagement):
  * `AGENTS.md`: added the Reporting Standard (canonical finding schema with `id`/`severity`/`confidence`, a severity rubric, and mandatory verification of Critical/High), a Scope Enforcement note, and sub-agent design principles for output discipline, one-owner-per-tool, and bounded CIDR fan-out.
  * `tools/index.md`: new "Output discipline (token budget)" section (redirect-then-inspect, source-side filtering, machine formats, return-digest-not-dump) and a "Timeouts" table.
  * `kali-audit.md`: CIDR host-discovery + host cap; OUTPUT DISCIPLINE directive; structured-asset layout (FINDINGS + RAW OUTPUT); deduped tool ownership (searchsploit/nikto/nuclei → Vulnerability Scanning only; dir brute force → Web Directory Enumeration only).
  * `kali-finish.md`: reads the structured FINDINGS block per asset instead of re-ingesting every raw dump; dedup by `id`; unverified scanner hits moved to an appendix.
  * `protocols/http.md`: aligned with the gobuster-over-dirb lesson, added `-maxtime`/output redirection, and a note on sub-agent tool ownership under the audit flow.
  * OpenCode agents (`kali.md`, `kali-worker.md`, `kali-service-enum.md`): same schema, output discipline, and one-owner rules.

## 2026-07-20
* **Initialization**: Seeded the bundle with baseline tool-efficiency notes already implicit in `AGENTS.md` (bounded intrusive runs, two-pass nmap discovery, scan timeouts). Future entries are consolidated automatically by `/kali-finish` from real engagements.
* **Restructure**: Moved the full tool catalog and per-service command playbooks out of `AGENTS.md` (which now covers process/methodology only) into this bundle: `tools/index.md` gained the complete tool reference catalog, and a new `protocols/` sub-bundle (20 files) became the process index for "which tool for which protocol/application."
* **Session 10.129.49.235 — knowledge consolidation**:
  * `nmap.md`: added pitfall about `--script vuln` transiently reporting ports as `filtered` on silent-drop hosts; re-run with `-sT -sV` to confirm.
  * `nuclei.md`: added pitfall about "unresponsive permanently (i/o timeout)" under load causing false-negative 0-match results; recommend `-c 5` to `-c 10` for slow targets.
  * `gobuster.md`: added note that `dirb` can be notably slower than `gobuster`; prefer gobuster for time-bounded enumeration.
  * New `commix.md`: `--ignore-stdin` required for non-TTY MCP invocations (undocumented flag); `--level=1 --technique=CT` more reliable than level-3 under concurrent load.
  * New `arjun.md`: JSON mode crashes with `AttributeError` in v2.2.7; fall back to manual probing. Redirecting endpoints may be skipped.
  * `tools/index.md`: linked `commix` and `arjun` to their new note files.
