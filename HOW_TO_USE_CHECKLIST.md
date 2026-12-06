# How to Use This Master Template — One-Page Checklist

**Keep this file in the Master Project.**  
Copy `MASTER_PROJECT_TEMPLATE.md` (not this checklist) into each new project.

---

## Before you start a new project

- [ ] Decide the project name, slug, and type (software / business-ops / general / mixed)
- [ ] Confirm you have the latest `MASTER_PROJECT_TEMPLATE.md` from this Master Project
- [ ] Create the new project folder or repository

## Set up the new project (5–10 minutes)

**If the project already has code or docs:**
- [ ] Copy `MASTER_PROJECT_TEMPLATE.md` into the new project (as `brain/MASTER_PROJECT.md` or at the root)
- [ ] Open a fresh AI agent chat in that project
- [ ] Paste the **Quick Start Prompt** (see `QUICK_START_PROMPT.md` or the bottom of the template)
- [ ] Let the agent scrape the repo/folder and fill every `{{PLACEHOLDER}}`
- [ ] Review the filled `brain/projects/{{PROJECT_SLUG}}.md`
- [ ] Check that unknowns are marked `UNKNOWN` (do not invent facts)
- [ ] Confirm the agent also created the supporting brain files

**If the project is brand new from scratch (empty folder):**
- [ ] Copy `MASTER_PROJECT_TEMPLATE.md` into the empty project
- [ ] Open a fresh AI agent chat
- [ ] Paste the **From Scratch Prompt** (see `QUICK_START_PROMPT_FROM_SCRATCH.md`)
- [ ] Answer the agent’s questions one by one
- [ ] Review the filled project file and remaining UNKNOWN items
- [ ] Confirm the supporting brain files were created

## After the first fill

- [ ] Manually correct or expand any weak sections
- [ ] Add 2–3 real facts to `brain/facts.md` with today’s date
- [ ] Record any decisions already made in `brain/decisions.md`
- [ ] Customize `brain/taste.md` with what you love / hate / always / never
- [ ] (Optional) Add a first skill in `skills/` for a repeated job

## Ongoing use

- [ ] Tell the agent to read `brain/AGENTS.md` + the project file before any new task
- [ ] After meaningful changes, update the project file and add new facts/decisions with dates
- [ ] Never delete files in `brain/` — only append
- [ ] When two brain files disagree, stop and decide which is correct
- [ ] Periodically copy improvements back to the Master Template if they are generally useful

## Quick reference

| File | Purpose |
|------|---------|
| `MASTER_PROJECT_TEMPLATE.md` | The blank template you copy |
| `brain/projects/{{SLUG}}.md` | The filled living document for one project |
| `brain/AGENTS.md` | Rules the agent must follow |
| `brain/facts.md` | Only verified facts |
| `brain/decisions.md` | Decisions + why + date |
| `brain/taste.md` | Preferences and standards |
| `sample-brain/` (this Master Project) | Reference example only — do not copy |

---

**Done when:** A new agent can open the project, read the brain files, and do useful work without extra explanation.

*Master Project · 2026-12-06*
