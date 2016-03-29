Merbot's administration uses rank system that differentiate privileges for each of rank.  
Higher rank inherits the privileges of the lower.

#### sudo
`sudo` user is the highest rank and have all privileges. It's inherits the privileges of `admin`, `owner` and `mod`.  
Initiallly, sudo is the bot account. But we can add sudo users later using `visudo` command.

`sudo` user can set the bot to autoleave, promote or demote another sudoers and administartors

***

#### admin  
`admin` is the second highest rank after `sudo` and inherits the privileges of `owner` and `mod`.  

`admin` can create group, globally ban user, add or remove groups, enabling or disabling groups, whitelisting or remove whitelist groups or users and promote or demote groups owners. 
***

#### owner  
`owner` is a group owners. It's inherits the privileges of `mod`.  

`owner` can set group settings and restriction and promote or demote moderators.
***

#### mod  
`mod` is the least privileged in rank system.

`mod` can kick, ban or invite users.

***

#### user  
`user` is default user.  
It's have no priveleges but can still issuing administrations commands; i.e print group's invite link, rules and descriptions.

***

#### ban  
`ban` is banned user. It's will be kicked out of the group and re-kicked if try to re-join.