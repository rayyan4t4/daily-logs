# Tech tip: git stash with a message

`git stash` without a message leaves you guessing later which stash is which.

```bash
git stash push -m "wip: navbar refactor before lunch"
```

List them clearly:

```bash
git stash list
```

And restore just one:

```bash
git stash apply stash@{1}
```

Named stashes turn a messy safety net into a tidy to-do list.
