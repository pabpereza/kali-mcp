---
type: Audit Playbook
title: HTTP/HTTPS audit playbook
description: Tools and steps for auditing a web service, including WordPress detection.
tags: [http, https, web, port-80, port-443, port-8080, port-8443]
timestamp: 2026-07-20T00:00:00Z
---

Ports: 80, 443, 8080, 8443, or any service identified as http/https.

# Tools used

[gobuster](../tools/gobuster.md), [nikto](../tools/nikto.md), [nuclei](../tools/nuclei.md), wpscan (if WordPress), sqlmap (if authorized), nmap (SSL scripts).

> **Ownership (in `/kali-audit`):** when this playbook runs under the audit orchestrator, directory brute force, nikto, nuclei and searchsploit are owned by the dedicated Web Directory Enumeration and Vulnerability Scanning sub-agents — the per-port Service Enumeration agent runs only steps 4–5 and 7 here, and skips 1–3/6 to avoid duplicate scans. Run the full list only for an ad-hoc single-service check outside the audit flow.

# Steps

1. `gobuster dir -u <url> -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -t 30 -q -o /tmp/workspace/gob.txt` for directory enumeration, then read the file. Prefer gobuster over dirb (dirb is notably slower — see `../tools/gobuster.md`); use `dirb` only as a fallback.
2. `nikto -h <url> -maxtime 120s -o /tmp/workspace/nikto.txt`, then `grep "+ " /tmp/workspace/nikto.txt`.
3. `nuclei -u <url> -severity critical,high,medium -c 10 -jsonl -o /tmp/workspace/nuclei.jsonl`, then extract with jq.
4. Check for common files: `robots.txt`, `sitemap.xml`, `.git/`, `.env`, `wp-login.php`, `/admin`, `/api`.
5. If WordPress detected (`wp-content`, `wp-admin`, `wp-login.php` in any result): `wpscan --url <url> --enumerate vp,vt,u --no-banner`.
6. For any discovered URL parameters, if authorized: `sqlmap -u "<url>" --batch --level=2 --risk=2`.
7. For HTTPS: `nmap -Pn <target> --script ssl-enum-ciphers,ssl-heartbleed`.
