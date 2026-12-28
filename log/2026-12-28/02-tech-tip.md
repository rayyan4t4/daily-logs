# Tech tip — 2026-12-28

## `git log` with a picture of your branch

```bash
git log --graph --oneline --decorate -15
```

One command, and you can see at a glance where each branch forked,
where it merged back, and which commit you are actually standing on.

Worth aliasing in `~/.gitconfig`:

```ini
[alias]
    lg = log --graph --oneline --decorate -15
```

Then it is just `git lg` — the first thing I run when I open a repo
I have not touched in a while.
