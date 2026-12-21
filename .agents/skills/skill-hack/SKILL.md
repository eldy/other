---
name: skill-hack
description: Use when asked to plan or describe lawful OSINT activities, audit public exposure, or examine browser-history artifacts on systems the user owns or is explicitly authorized to inspect.
license: MIT
user-invocable: true
---

# Skill: OSINT Activities

## Purpose

Describe and conduct Open-Source Intelligence (OSINT) work as a lawful, evidence-based research process. Emphasize publicly available information, source validation, and defensive exposure assessment.

## Rules of engagement

- Define the question, target, time frame, and expected deliverable before collecting data.
- Confirm that the activity is legal and authorized. Use only public or explicitly provided sources.
- Do not bypass authentication, access private accounts, collect credentials, harass people, or build invasive profiles.
- Minimize personal data, protect collected files, and define a retention and deletion period.
- Treat browser history as private local evidence, not as public OSINT. Inspect it only on the user's own system or with explicit authorization for that system and account.

## OSINT workflow

1. **Prepare:** write down objectives, scope, constraints, and search terms.
2. **Collect:** consult search engines, official websites, public records, public social-media pages, and other lawfully accessible sources relevant to the question.
3. **Preserve context:** record the source URL, publication and retrieval dates, and an excerpt or identifier supporting each fact.
4. **Validate:** corroborate important findings with independent sources and distinguish facts, assumptions, and unresolved leads.
5. **Report:** provide concise findings with citations, confidence levels, limitations, and recommended defensive actions.

For technical exposure reviews, public DNS, WHOIS/RDAP, and certificate-transparency records may be reviewed when relevant and lawful. Do not probe or scan systems unless separately authorized.

## Local browser-history tool

The repository includes `browserhistory/browserhistory.py`. It discovers Firefox (`places.sqlite`) and Chromium-family (`History`) databases below a supplied directory, copies each database and its WAL/SHM files to a temporary directory, and prints the most recent visited URLs without modifying the original database.

From the repository root, analyze only an explicitly authorized profile directory:

```bash
python3 browserhistory/browserhistory.py -n 10 --per-file /path/to/authorized/profile
```

- `-n 10` limits output to ten rows per file with `--per-file`.
- Avoid `-a` and `-u` unless access to every targeted account is explicitly authorized; `-a` scans `/home` and `/root`, and root privileges may be required.
- Handle output as sensitive personal data and do not include visited URLs in reports unless necessary and authorized.

## Output format

- Objective and scope
- Sources consulted with dates
- Verified findings and confidence
- Uncertainties and contradictory evidence
- Privacy and legal constraints
- Defensive recommendations
