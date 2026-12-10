# Mini how-to — 2026-12-10

## Check which process is using a port (Linux)

1. Find the process holding the port:

```bash
sudo ss -tulpn | grep :8000
```

2. Note the PID, then inspect it:

```bash
ps -p <PID> -o pid,cmd
```

3. Stop it cleanly if it is yours:

```bash
kill <PID>
```

Use `kill -9` only when the process ignores a normal kill.
`ss` is faster than `netstat` and ships with most distros by default.
