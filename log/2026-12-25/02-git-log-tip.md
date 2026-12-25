# Tech tip: `git log` with a picture

When a repo's history gets confusing, a one-line graph makes it obvious:

```bash
git log --oneline --graph --decorate --all -20
```

- `--graph` draws the branch/merge lines
- `--decorate` shows branch and tag names
- `--all` includes every branch, not just the current one

Save it as an alias and you'll use it daily:

```bash
git config --global alias.lg \
  "log --oneline --graph --decorate --all -20"
```

Then `git lg` is all you need.
