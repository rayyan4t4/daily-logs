# Mini How-To — 2026-12-08

## Check which process is using a port (Linux)

```bash
# Find the process listening on port 8000
sudo lsof -i :8000

# Or with ss (no sudo needed for your own processes)
ss -tulpn | grep 8000
```

Then kill it by PID if needed:

```bash
kill <PID>
# Force it if it ignores the first signal:
kill -9 <PID>
```

This saves you from the classic "address already in use" error
when restarting a dev server.
