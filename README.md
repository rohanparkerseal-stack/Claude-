# Novel Editing Workflow

Push chapters, get editorial feedback automatically. See `chapters/README.md` and `reports/README.md`
for how the folders work; `.github/workflows/analyze-chapter.yml` is the automation itself.

## One-time setup

1. Add an `ANTHROPIC_API_KEY` secret to this repo: **Settings → Secrets and variables → Actions →
   New repository secret**, name `ANTHROPIC_API_KEY`, value from
   [console.anthropic.com](https://console.anthropic.com/settings/keys).
2. That's it. Push a chapter to `chapters/` (e.g. `chapters/chapter-01.md`) and the workflow runs
   automatically, committing reports back to your branch under `reports/`.

## Usage

- Add or edit a file in `chapters/` and push.
- Check the Actions tab for progress; when it finishes, pull to get `reports/chapter-XX.md` and
  the updated `reports/manuscript-summary.md`.
- To re-run analysis on a chapter without editing it, use **Actions → Analyze Chapter → Run workflow**
  and specify the chapter path.
