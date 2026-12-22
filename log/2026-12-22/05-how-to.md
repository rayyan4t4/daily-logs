# Mini how-to — check a port in use on Linux

When a dev server refuses to start because the port is taken:

```bash
# who is listening on port 8000?
ss -tlnp | grep 8000

# or, with lsof:
lsof -i :8000

# free it (replace <PID> with the number shown):
kill <PID>
```

`ss` ships with iproute2 on almost every distro, so it works even
when `netstat` is not installed. Add `-p` to see the process name.
