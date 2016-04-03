It's a good practice to not running root for non administration task. [`telegram-cli` doesn't run if you try to run it as root](//github.com/vysheng/tg/issues/563#issuecomment-106759216) (If you are connecting via SSH to a VPS, chances are you are logged in as root).  
To set up a new user, for example: `iza`:
```bash
adduser iza
```
This command should set up user info eg. password.

Then, add newly created user to `sudoer` group
```bash
adduser iza sudo
```

Now logout from current session and log in to the new user that you set up (or logout and back in).