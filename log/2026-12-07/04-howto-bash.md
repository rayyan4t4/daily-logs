# Mini How-To — 2026-12-07

## Find the biggest files in a directory

A quick way to see what is eating disk space:

```bash
du -ah . | sort -rh | head -20
```

What it does:

1. `du -ah .` — lists every file and folder under the current directory
   with human-readable sizes.
2. `sort -rh` — sorts largest first.
3. `head -20` — keeps only the top 20.

Add `--max-depth=1` to `du` when you only want the top-level folders:

```bash
du -ah --max-depth=1 . | sort -rh | head -20
```
