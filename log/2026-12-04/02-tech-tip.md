# Tech Tip — 2026-12-04

## `git log` with a readable one-line graph

```bash
git log --graph --oneline --decorate -20
```

Add it as an alias once and stop typing the flags:

```bash
git config --global alias.lg "log --graph --oneline --decorate -20"
```

Then `git lg` shows the last 20 commits as a compact branch graph —
the fastest way to see where a branch diverged before you merge.
