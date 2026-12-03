# Tech tip: `git stash` with a message

`git stash` without a message is a trap — a week later you have five
entries all called "WIP on main" and no idea which is which.

Name your stashes:

```bash
git stash push -m "wip: navbar before refactor"
```

Then list them with meaning:

```bash
git stash list
# stash@{0}: On main: wip: navbar before refactor
```

And restore just the one you want:

```bash
git stash apply stash@{0}
```

Small habit, saves real confusion on busy branches.
