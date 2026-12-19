# Tech tip: `git restore` beats `git checkout` for undoing changes

`git checkout -- <file>` still works, but it does two jobs at once
(switching branches *and* discarding changes), which is how people
accidentally lose work.

Since Git 2.23, the jobs are split:

```bash
# Discard unstaged changes in a file
git restore file.txt

# Unstage a file, keep the edits
git restore --staged file.txt

# Discard everything, including staged changes
git restore --staged --worktree file.txt
```

`restore` can only touch files, never switch branches — so there is
no way to fat-finger your way onto another branch while undoing an edit.
