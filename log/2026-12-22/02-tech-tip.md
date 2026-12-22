# Tech tip — git stash, the right way

`git stash` saves uncommitted changes, but plain `git stash` hides
untracked files. Two habits that make it reliable:

- `git stash -u` — include untracked files, so nothing is left behind.
- `git stash list` and `git stash apply stash@{0}` — apply instead of pop,
  so the stash stays saved until you are sure the merge worked.

Name important stashes: `git stash push -m "wip: auth refactor"`.
A named stash is much easier to find a week later than `stash@{3}`.
