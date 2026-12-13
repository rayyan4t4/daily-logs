# Snippet: find the largest files in a folder

Handy when disk space mysteriously vanishes:

```bash
du -ah . | sort -rh | head -20
```

For a single directory tree, human-readable and sorted:

```bash
du -sh */ | sort -rh
```

And to find just files over 100 MB:

```bash
find . -type f -size +100M -exec ls -lh {} \;
```

Run it in `~/Downloads` first — that folder is usually the culprit.
