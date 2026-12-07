# Tech Tip — 2026-12-07

## Use `git log --oneline --graph` to see your branch at a glance

When a repo has several branches, a plain `git log` is hard to read.

```bash
git log --oneline --graph --all --decorate -20
```

It shows the last 20 commits across all branches, with a small ASCII graph
so you can see where branches forked and merged — much faster than opening
a GUI when you just need a quick picture.

Tip: alias it once and never type it again:

```bash
git config --global alias.lg "log --oneline --graph --all --decorate -20"
```
