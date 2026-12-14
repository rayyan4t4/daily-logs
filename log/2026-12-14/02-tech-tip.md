# Tech tip: `git log` with a graph you can actually read

`git log --oneline --graph --decorate --all` shows every branch at a
glance — useful when a repo has feature branches flying around.

Make it a habit with an alias:

    git config --global alias.lg "log --oneline --graph --decorate --all"

Then `git lg` gives you the whole picture in one screen.
