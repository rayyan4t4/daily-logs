# Tech tip: search a whole project without the noise

`grep -r` works, but it also digs through `.git`, `node_modules` and
build folders. `ripgrep` (`rg`) skips all of that by default and
respects your `.gitignore`:

```bash
rg "TODO"            # search the current project
rg -n "def main"     # with line numbers
rg -t py "import"    # only Python files
rg -i "error" logs/  # case-insensitive, in one folder
```

Install it with `apt install ripgrep` or `brew install ripgrep`.
Once you get used to it, plain `grep -r` starts to feel like
searching a library by reading every book spine by hand.
