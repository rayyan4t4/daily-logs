# Tech tip: git log graph

A readable one-line history:

```bash
git log --oneline --graph --decorate -20
```

Add `--all` to see other branches too. It makes spotting where a
branch diverged (or where a merge actually landed) much faster
than reading full commit messages.
