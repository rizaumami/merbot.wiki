`merbot` is group administration bot. It's have to stays up 24/7 to service the groups, so the wisest way to deploy `merbot` is to deployed it in to a reliable server. How could we keep keep merbot running even after we logout from the server?

Luckily, `merbot` have an [upstart](https://wiki.ubuntu.com/Upstart) daemon. So, if your server is Ubuntu or Ubuntu based or whatever distro that support `upstart`, you can just execute `./merbot upstart`.

What if `upstart` (for whatever reasons) is not possible to be installed in our server?
This page will cover how to run `merbot` and keep it running after we logout of the server.

## Run merbot in background

#### 1. nohup

`nohup` mean _no hang up_. `nohup` allows you to run `mernot` in the background and keep it running by bypasses the signal hang up, making it possible to run commands in the background even when the terminal is off.
```sh
nohup ./merbot &>/dev/null &
```
`/dev/null` part is to redirect `nohup` output to `/dev/null`, so it wont create `nohup.out` file.


#### 2. Terminal Multiplexer

From [terminal multiplexer wiki](https://en.wikipedia.org/wiki/Terminal_multiplexer):
> A terminal multiplexer is a software application that can be used to multiplex several virtual consoles, allowing a user to access multiple separate login sessions inside a single terminal window, or detach and reattach sessions from a terminal. It is useful for dealing with multiple programs from a command line interface, and for separating programs from the session of the Unix shell that started the program, particularly so a remote process continues running even when the user is disconnected.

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