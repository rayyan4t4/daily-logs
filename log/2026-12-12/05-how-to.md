# Mini how-to: find what is using a port (Linux)

```bash
ss -tlnp | grep :8000
```

- `-t` TCP, `-l` listening only
- `-n` numeric ports, no name lookup
- `-p` show the process (may need sudo for other users' processes)

Then stop it by PID if it is yours: `kill <pid>`.
