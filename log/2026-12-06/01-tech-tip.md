# Tech tip — 2026-12-06

## `git log` with a graph, in one line

```bash
git log --oneline --graph --all --decorate -20
```

- `--graph` draws the branch/merge structure.
- `--decorate` shows branch and tag names next to commits.
- `-20` keeps it to the last twenty commits so the output stays readable.

I keep this as an alias so I never have to type the flags:

```bash
git config --global alias.lg "log --oneline --graph --all --decorate -20"
```

Then `git lg` is all it takes.
