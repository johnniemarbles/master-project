# Quick Start Prompt

Copy everything inside the code block below and paste it into a new AI agent chat **after** you have copied `MASTER_PROJECT_TEMPLATE.md` into the new project.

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

This prompt also lives at the bottom of `MASTER_PROJECT_TEMPLATE.md`.

*Master Project · 2026-12-06*
