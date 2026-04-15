# job_agent — Autonomous Job Search Agent

An autonomous Claude Code agent that searches multiple job boards, filters against
personal criteria, deduplicates results, and writes structured Markdown reports
directly to an Obsidian vault via Syncthing.

---

## What It Does

Runs on a cron schedule (no manual trigger needed). Each run:

1. Reads search criteria and filters from Markdown knowledge files
2. Skips any posting already seen (rolling 90-day dedup list)
3. Queries job board APIs in sequence
4. Writes a dated Markdown report to the Obsidian vault
5. Updates its own task list to log completion

Three search types run on independent schedules:
- **W2 web dev** — Tue/Thu 8am UTC
- **W2 project management** — Tue/Thu 9am UTC
- **Freelance/contract** — Mon/Wed/Fri 8am UTC

Each run queries multiple sources, deduplicates against a rolling 90-day list, and writes
a dated Markdown report to the vault.

---

## Architecture

```
cron dispatcher (VPS)
    └── reads task-list.md for [trigger] or scheduled tasks
    └── invokes: claude --print --allowedTools "Read,Write,WebFetch,Bash" < CLAUDE.md

CLAUDE.md (agent instructions)
    ├── loads .env (API keys)
    ├── reads knowledge/ (criteria, dedup list, blacklist)
    ├── queries job board APIs
    ├── writes reports/[type]/YYYY-MM-DD.md
    └── updates task-list.md + knowledge/seen-postings.md

Syncthing
    └── syncs reports/ to MacBook Obsidian vault in real time
```

**Key design principle:** The agent is fully defined in a single Markdown file (`CLAUDE.md`).
No Python, no Node, no build step — just Claude reading instructions and calling APIs.

---

## Job Board Sources

| Source | Method | Coverage |
|---|---|---|
| We Work Remotely | RSS feed | Remote-first roles |
| Post Status Jobs | RSS feed | WordPress ecosystem |
| JSearch (OpenWeb Ninja) | REST API (`api.openwebninja.com`) | LinkedIn, Indeed, ZipRecruiter, Glassdoor |
| Adzuna | REST API | Aggregated US job boards |

---

## Report Output

Each report is a Markdown table with company, title, salary range, remote status,
date posted, and apply link — plus per-posting notes and a summary of hiring trends.

Example output (abbreviated):

```markdown
# W2 Job Search Report — 2026-03-05

| Company | Job Title | Remote | Salary Range | Date Posted | Apply Link |
|---------|-----------|--------|--------------|-------------|------------|
| Acme Co | Front-End Developer | Remote | $90k–$110k | 2026-03-03 | [link] |
...

## Summary
**Hiring trends:** Strong demand for WordPress + React hybrid roles...
**Standout roles:** Acme Co — strong culture signal, matches all criteria
```

---

## Tech Stack

- **Claude Code** — agent runtime (claude CLI, `--print` mode)
- **JSearch API (OpenWeb Ninja)** — job board aggregation (LinkedIn, Indeed, ZipRecruiter, Glassdoor)
- **Adzuna API** — supplementary job board data
- **We Work Remotely RSS** — remote-first listings
- **Syncthing** — vault sync (VPS → MacBook)
- **Cron** — scheduling on self-hosted VPS

---

## Files

```
job_agent/
├── CLAUDE.md                     # Agent instructions (source of truth)
├── task-list.md                  # Trigger and run log
├── .gitignore
├── knowledge/
│   ├── criteria-w2.md            # W2 web dev search filters
│   ├── criteria-pm-w2.md         # W2 project manager search filters
│   ├── criteria-freelance.md     # Freelance search filters
│   └── blacklist.md              # Excluded companies/terms
└── reports/                      # gitignored — generated output
    ├── w2/
    ├── pm/
    └── freelance/
```

---

## Running Locally

Requires the [Claude CLI](https://docs.anthropic.com/en/docs/claude-code) and API keys
in a `.env` file (not included).

```bash
# Trigger a manual run
echo "[ ] W2 weekly run [trigger]" >> task-list.md

# Or invoke directly
claude --print --allowedTools "Read,Write,WebFetch,Bash" "$(cat CLAUDE.md)"
```
