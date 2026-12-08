# Tech Tip — 2026-12-08

## `git log` with a file filter

To see only the commits that touched a specific file:

```bash
git log --oneline -- path/to/file.py
```

Add `-p` to see the actual diffs, or `--follow` to keep tracking
the file across renames:

```bash
git log --oneline --follow -- path/to/file.py
```

Handy when you inherit a codebase and want to know *why* a file
looks the way it does.
