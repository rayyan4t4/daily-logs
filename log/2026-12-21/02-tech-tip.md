# Tech tip — `git log` with a picture

When a repo history gets confusing, a one-line graph beats scrolling
through `git log`:

```bash
git log --oneline --graph --decorate --all -20
```

- `--graph` draws the branch merges
- `--decorate` shows branch and tag names
- `-20` keeps it to the last twenty commits

Alias it once and it becomes a habit:

```bash
git config --global alias.lg "log --oneline --graph --decorate --all -20"
```

Then `git lg` is all you type.
