# Quick Start Prompt — New Project From Scratch

Use this version when the project is brand new (empty folder, no code, no README, nothing to scrape).

Copy everything inside the code block below and paste it into a new AI agent chat **after** you have copied `MASTER_PROJECT_TEMPLATE.md` into the empty project.

```
This is a brand-new project from scratch. There is no existing code or docs to scrape.

1. Ask me the following (one question at a time) and fill the template from my answers:
   - Project name and slug
   - One-line description
   - Project type (software / business-ops / general / mixed)
   - Goal and why it matters
   - Success criteria
   - Owner / team
   - Current stage
   - Any known constraints or tools we already decided on

2. Replace every {{PLACEHOLDER}} with the answers I give. Mark anything still unknown as UNKNOWN.

3. Create the brain/ folder and write:
   - brain/AGENTS.md
   - brain/projects/{{PROJECT_SLUG}}.md (filled template)
   - brain/facts.md
   - brain/decisions.md
   - brain/taste.md (starter version)

4. Show me the filled brain/projects/{{PROJECT_SLUG}}.md and list remaining UNKNOWN items.
```

---

For projects that already have code or docs, use `QUICK_START_PROMPT.md` instead.

*Master Project · 2026-12-06*
