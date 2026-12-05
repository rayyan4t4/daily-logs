# Tech Tip — 2026-12-05

## Search your shell history by command, not by scrolling

In bash or zsh, press `Ctrl+R` and start typing any part of a past command.
Press `Ctrl+R` again to cycle through older matches, and `Enter` to run the one you want.

To make history search even better, add this to `~/.bashrc` or `~/.zshrc`:

```bash
export HISTSIZE=10000
export HISTFILESIZE=20000
```

A bigger history means the command you ran three months ago is still one
`Ctrl+R` away instead of lost forever.
