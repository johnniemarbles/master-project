# MASTER AI AGENT PROJECT TEMPLATE

> **How to use this file (Master Template)**
>
> This file lives in your **Master Project** and is the single source of truth for spinning up new projects.
> See also `HOW_TO_USE_CHECKLIST.md` in the Master Project for the full one-page checklist.
>
> 1. Copy this entire file into a new project (as `brain/MASTER_PROJECT.md` or keep it at the root).
> 2. Tell your AI agent the Quick Start Prompt at the bottom (or paste it directly).
>    - Existing project (has code/docs): use the prompt in `QUICK_START_PROMPT.md` or the section below.
>    - Brand-new project from scratch (empty folder): use the prompt in `QUICK_START_PROMPT_FROM_SCRATCH.md`.
> 3. The agent fills every `{{PLACEHOLDER}}` with accurate, project-specific information, creates the supporting `brain/` files, and never invents facts (mark unknowns as `UNKNOWN`).
> 4. Review the filled version, then keep the original master template here for the next project.
>
> This template is based on Greg Isenberg’s guide for getting real leverage from AI agents. It works for software/coding, business/operations, and general/multi-purpose projects.

---

## Project Identity

- **Project Name**: `{{PROJECT_NAME}}`
- **Project Slug**: `{{PROJECT_SLUG}}` (lowercase, hyphenated, e.g. `pii-crm`)
- **One-line Description**: `{{PROJECT_ONE_LINE}}`
- **Primary Repository / Location**: `{{PRIMARY_REPO_URL}}` (GitHub URL, folder path, or "none")
- **Live URL / App / Product**: `{{LIVE_URL}}`
- **Owner / Company / Team**: `{{OWNER_OR_COMPANY}}`
- **Current Stage**: `{{CURRENT_STAGE}}` (e.g. idea, active development, pre-launch, maintenance, onboarding, operations)
- **Project Type**: `{{PROJECT_TYPE}}` (software / business-ops / general / mixed)

## Goal & Why It Matters

**Goal**: `{{PROJECT_GOAL}}`

**Why it matters**: `{{WHY_IT_MATTERS}}`

**Success looks like**: `{{SUCCESS_CRITERIA}}`

## Context (what already exists)

- **Key source folders / areas**: `{{KEY_SOURCE_FOLDERS}}`
- **Important files the agent should read first**:
  - `{{KEY_FILE_1}}`
  - `{{KEY_FILE_2}}`
  - `{{KEY_FILE_3}}`
- **Tech stack / Tools** (for software): `{{TECH_STACK}}`
- **Business tools / Systems** (for ops): `{{BUSINESS_TOOLS}}`
- **Design system / UI / Brand notes**: `{{UI_THEME_NOTES}}`
- **Recent important changes / PRs / decisions**: `{{RECENT_CHANGES}}`
- **Known constraints**: `{{KNOWN_CONSTRAINTS}}`

## Done Looks Like (for typical work on this project)

`{{DONE_LOOKS_LIKE}}`

## Avoid

`{{AVOID_LIST}}`

## Check Your Work

`{{CHECK_YOUR_WORK}}`

---

## Adapting for Different Project Types

- **Software / coding**: Emphasize tech stack, key source folders, PR history, package.json, tests, and deployment.
- **Business / operations**: Emphasize processes, owners, tools (CRM, spreadsheets, Slack), success metrics, and recurring ops tasks.
- **General / multi-purpose**: Keep both technical and operational sections; mark unused ones as N/A.
- The agent should keep relevant sections and mark irrelevant ones `N/A` or remove them after filling.

---

## Supporting Memory Files to Create

After filling the placeholders above, the agent should also generate these files (one page each):

### brain/AGENTS.md
```markdown
# Agent Rules for {{PROJECT_NAME}}

Before any task:
- Read this file, brain/me.md (if present), brain/voice.md (if present), brain/facts.md, and brain/projects/{{PROJECT_SLUG}}.md.
- Never delete anything in the brain/ folder. Always add new facts with today's date.
- If two files disagree, stop and ask which is correct.
- If you are unsure whether something is true, ask instead of guessing.

Decisions the agent may make alone:
- {{SAFE_DECISIONS}}

Decisions that always need human approval:
- {{NEEDS_APPROVAL}}
```

### brain/projects/{{PROJECT_SLUG}}.md
(The filled version of this template, plus current status, open questions, and next actions.)

### brain/facts.md
True, verified facts about the project, company, product, or process that agents are allowed to state. One fact per line with date.

### brain/decisions.md
Major decisions already made, with date, what was decided, and why.

### brain/taste.md
- Work I love on this project:
- Work I hate:
- Always:
- Never:
- The bar:

### skills/
One skill (markdown file) per repeated job (weekly update, PR review, status report, onboarding, etc.).

### evals/
Pass/fail test cases for the most important skills.

---

## Quick Start Prompt for the Agent

Copy and paste this into a new project after adding the template:

```
You are setting up the project brain using MASTER_PROJECT_TEMPLATE.md (or brain/MASTER_PROJECT.md).

1. Scrape the current repository / project folder. Read README, recent commits/PRs, key source files, package.json (if present), existing docs, and any business process notes.
2. Replace every {{PLACEHOLDER}} in the template with accurate, project-specific information. Never invent facts. If something is unknown, leave the placeholder or mark it UNKNOWN.
3. Create the brain/ folder and write:
   - brain/AGENTS.md
   - brain/projects/{{PROJECT_SLUG}}.md (the fully filled template + current status)
   - brain/facts.md (only verified facts)
   - brain/decisions.md (from recent changes and comments)
   - brain/taste.md (starter version)
4. Show me the filled brain/projects/{{PROJECT_SLUG}}.md when done and list any remaining UNKNOWN items.
```

---

## Example Filled Snippet (for reference only — do not copy into new projects)

*(This is an old example from a software project. Delete or replace when using the template.)*

- **Project Name**: Example CRM
- **Project Slug**: example-crm
- **One-line Description**: Internal CRM and compliance platform for brokers and staff
- **Primary Repository**: https://github.com/example/crm
- **Owner / Company**: Example Co
- **Current Stage**: Active development
- **Tech stack**: TypeScript, Fastify, Preact, Postgres

---

*Template version: 2026-12-06 · Master Project · Based on Greg Isenberg's AI agent guide*
