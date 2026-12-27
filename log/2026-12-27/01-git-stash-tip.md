# Tech tip — `git stash` with a message

`git stash` without a message leaves you guessing later which stash is which.

```bash
git stash push -m "wip: auth refactor before rebase"
git stash list
```

Give every stash a short label. Future-you will thank present-you when
there are five stashes and only one of them is the right one.
