# Tech tip — `git log` by day

When a repo has noisy history, filter the log to one day with `--since`
and `--until`:

```bash
git log --since="2026-12-29 00:00" --until="2026-12-29 23:59" --oneline
```

Add `--author="Rayyan"` to see only your own commits, or `--stat`
to see which files each commit touched. Handy for a quick end-of-day
review of what actually landed, instead of scrolling the full log.
