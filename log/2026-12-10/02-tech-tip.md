# Tech tip — 2026-12-10

## Re-run only the failed part of a long command

When a long shell pipeline fails halfway, do not re-run everything.
Use `set -o pipefail` so the exit code reflects the failing stage,
then re-run just that stage.

```bash
set -o pipefail
curl -s https://example.com/data.json | jq . | tee out.json
```

And in git, `git rebase --abort` is your friend — a messy rebase
is almost always recoverable if you stop before forcing anything.

Tip of the day: learn the undo command of every tool you use daily.
