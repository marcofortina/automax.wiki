# Wiki Maintenance

The wiki should stay operational and decision-oriented. Stable manuals belong in GitHub Pages.

## What belongs in the wiki

Good wiki content:

- roadmap notes;
- design decisions;
- real smoke evidence;
- troubleshooting from real failures;
- candidate roadmap items not yet accepted into the manual;
- operational notes that change often.

## What does not belong in the wiki

Avoid duplicating:

- full plugin reference;
- stable CLI manual;
- job DSL reference;
- installation manual;
- generated documentation.

Update `docs/` and GitHub Pages instead.

## Updating the wiki

Clone the wiki repository:

```bash
git clone git@github.com:marcofortina/automax.wiki.git
cd automax.wiki
```

Copy or edit Markdown files, then:

```bash
git status
git add .
git status
git commit -m "update Automax wiki notes"
git push
```

## Suggested convention

Keep page names stable and linkable:

```text
Home.md
Roadmap.md
Design-Decisions.md
Development-Workflow.md
Runtime-Smoke-Tests.md
Database-Smoke-Tests.md
Security-Notes.md
Known-Limitations.md
Future-Ideas.md
Troubleshooting.md
Wiki-Maintenance.md
```
