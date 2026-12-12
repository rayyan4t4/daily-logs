# Tech tip: git log, but readable

One line per commit, with a graph:

```bash
git log --oneline --graph --decorate -20
```

Add `--all` to see every branch. Much easier to follow than the default multi-line output when checking what landed today.
