# A. Set up a user
It's a good practice to not running root for non administration task. [`telegram-cli` doesn't run if you try to run it as root](//github.com/vysheng/tg/issues/563#issuecomment-106759216) (If you are connecting via SSH to a VPS, chances are you are logged in as root), so we need to set up a new user:
```bash
adduser merbot
```
This command should set up user info eg. password.

Then, add newly created user to `sudoer` group
```bash
adduser merbot sudo
```

Now logout from current session and log in to the new user that you set up (or logout and back in).

# B. Installation
## B.1. Dependencies
(from [vysheng/tg/README.md: Linux and BSDs](https://github.com/vysheng/tg/blob/master/README.md#linux-and-bsds))
#### Debian
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev libjansson-dev libpython-dev make unzip git redis-server g++
```

#### Ubuntu
```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev make unzip git redis-server g++ libjansson-dev libpython-dev expat libexpat1-dev
```

#### Gentoo
```bash
sudo emerge -av sys-libs/readline dev-libs/libconfig dev-libs/openssl dev-lang/lua dev-libs/libevent dev-libs/jansson
```
#### Fedora
```bash
sudo yum install lua-devel openssl-devel libconfig-devel readline-devel libevent-devel libjansson-devel git redis gcc make unzip gcc-c++ expat-devel
```
#### FreeBSD
```bash
pkg install libconfig libexecinfo lua52
```
#### OpenBSD
```bash
pkg_add libconfig libexecinfo lua
```
#### Mac OS X
Check out [vysheng/tg/README.md: Mac OS X](https://github.com/vysheng/tg/blob/master/README.md#mac-os-x)
### Required packages
If you use a different package manager than the ones above, the following is a list of required packages:
```
libreadline-dev (readline)
libconfig-dev (libconfig)
libssl-dev (openssl)
lua5.2
liblua5.2-dev (liblua)
libevent-dev
libjansson-dev (libjansson)
libpython-dev
make
unzip
git
redis-server (redis)
g++
```
## B.2. Bot installation
```bash
cd $HOME
git clone https://github.com/rizaumami/merbot.git
cd merbot
./merbot install
./merbot # Will ask you for a phone number & confirmation code.
```

### One command
To install everything on this page (except new user) in one command on debian-based distros, use: (useful for VPS deployment)
```bash
sudo apt-get update; sudo apt-get upgrade -y --force-yes; sudo apt-get dist-upgrade -y --force-yes; sudo apt-get install libreadline-dev libconfig-dev libssl-dev lua5.2 liblua5.2-dev libevent-dev libjansson* libpython-dev make unzip git redis-server g++ -y --force-yes && git clone https://github.com/rizaumami/merbot.git && cd merbot && ./merbot install && ./merbot
```
After running that command, leave the VPS for a few minutes (depends on the speed of the VPS) to download and compile everything and when you come back you should just have to enter your phone number.

### upstart
If you use Ubuntu (based), which is use `upstart` as an event-based init daemon, you can create an `upstart` script to manage `merbot` as a daemon.

```bash
./merbot upstart
```

And then, now you can:

- `sudo start merbot` to start merbots daemon
- `sudo stop merbot` to stop merbots daemon
- `sudo restart merbot` to restart merbots daemon
- `sudo status merbot` to see merbots daemon status

### systemd
If you used `systemd` based system, create `merbot.service` unit files using following command:
```bash
./merbot systemd
```

And then, now you can:

- `systemctl --user start merbot` to start merbot
- `systemctl --user stop merbot` to stop merbot
- `systemctl --user restart merbot` to restart merbot
- `systemctl --user status merbot` to see merbots service status
- `systemctl --user disable merbot` to disable merbots service
- `systemctl --user enable merbot` to enable merbots service