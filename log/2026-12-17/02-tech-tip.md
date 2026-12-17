# Tech tip: `git stash` with a message

## 2026-12-17

A bare `git stash` leaves you guessing later. Name your stashes:

```bash
git stash push -m "wip: half-done auth refactor"
git stash list
git stash pop stash@{0}
```

Why it helps:

- You can keep several stashes at once without confusion.
- `git stash list` reads like a to-do list instead of a mystery pile.
- It pairs well with `git stash apply` when you want to keep a copy.
