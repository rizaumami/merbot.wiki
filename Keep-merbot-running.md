## Run merbot in background

#### tmux
-- TODO
## Run merbot as a daemon

#### upstart

If you use Ubuntu (based), which is use `upstart` as an event-based init daemon, you can create an `upstart` script to manage `merbot` as a daemon.

```bash
./merbot upstart
```

And then, now you can:

- `sudo start merbot` to start merbots daemon
- `sudo stop merbot` to stop merbots daemon
- `sudo restart merbot` to restart merbots daemon
- `sudo status merbot` to see merbots daemon status