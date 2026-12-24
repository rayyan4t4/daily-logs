# Tech tip: `git log` that actually reads well

The default `git log` is a wall of text. This one-liner turns it into a compact, readable history:

```bash
git log --oneline --graph --decorate --all -20
```

- `--oneline` — one commit per line
- `--graph` — draws the branch merges as ASCII art
- `--decorate` — shows branch and tag names
- `-20` — last 20 commits only

Save it as an alias so you never type it again:

```bash
git config --global alias.lg "log --oneline --graph --decorate --all -20"
```

Then `git lg` is all you need before a standup.
