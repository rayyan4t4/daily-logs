# Mini how-to: find what is eating disk space

```bash
du -sh ~/workspace/* | sort -rh | head -10
```

For a deeper look at one folder:

```bash
du -h --max-depth=2 ~/workspace | sort -rh | head -20
```

Rule of thumb: check stale venvs, old model checkpoints and forgotten downloads first — they are usually the biggest wins.
