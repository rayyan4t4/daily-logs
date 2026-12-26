# Tech tip: `git log` by date

Show only today’s commits in any repo:

```bash
git log --since="2026-12-26 00:00" --until="2026-12-26 23:59" --oneline
```

Add `--author="rayyan4t4"` to filter to your own commits, or `--stat` to see which files changed.

Useful at the end of the day to check what actually shipped versus what only felt busy.
