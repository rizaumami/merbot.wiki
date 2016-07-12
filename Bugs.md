### Installation successfull but bot will not respond

This is because of `bot/bot.lua` failed to insert our id into `sudo_user` table.  
Please delete `data/config.lua` and rerun `./merbot.lua` or edit `data/config.lua` manually.

---

### Bot not working on supergroup

This is because of `telegram-cli` bug which cannot read messages in a supergroup with more than 200 members.  
No workarounds yet.