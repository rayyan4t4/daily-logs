# Mini how-to: make an SSH key for GitHub

Stop typing your password on every push:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

Press Enter to accept the default location, and set a passphrase
(or leave it empty).

Start the agent and add the key:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Copy the public key and paste it under GitHub → Settings → SSH keys:

```bash
cat ~/.ssh/id_ed25519.pub
```

Test it with `ssh -T git@github.com` — you should see a greeting.
