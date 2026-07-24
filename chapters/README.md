# Chapters

Drop your manuscript chapters in this folder as Markdown or plain text files, one per chapter, named so they sort in reading order:

```
chapters/chapter-01.md
chapters/chapter-02.md
chapters/chapter-03.md
...
```

Each file should contain just the chapter's prose (a title heading at the top is fine).

## What happens when you push a chapter

Pushing a new or edited file under `chapters/` triggers `.github/workflows/analyze-chapter.yml`, which:

1. Analyses the changed chapter(s) for strengths, weaknesses, and submission-readiness against UK trade publishing standards.
2. Writes a per-chapter report to `reports/chapter-XX.md`.
3. Updates `reports/manuscript-summary.md` — a running assessment of the whole manuscript so far (arcs, pacing, consistency, overall verdict).
4. Commits the reports back to your branch.

See `reports/README.md` for how to read the output.
