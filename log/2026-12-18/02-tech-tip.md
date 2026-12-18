# Tech tip — `git log` with a graph

When a repo history gets messy, a one-line graph view helps a lot:

```bash
git log --oneline --graph --decorate --all -20
```

- `--graph` draws the branch lines
- `--decorate` shows branch and tag names
- `--all` includes every branch, not just the current one

Alias it once and never type it again:

```bash
git config --global alias.lg "log --oneline --graph --decorate --all -20"
```

Then `git lg` is all you need.
