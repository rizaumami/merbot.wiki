Formatted message (**bold**, _italic_ and `monospace` fonts) is lovely. Unfortunately, `telegram-cli` and normal accounts unable to send a formatted message.  
A kind of simple but also complicated way so `merbot` could send pretty message is by utilize a bot API to send formatted messages.  

Before proceed to deploy `merbot`, please keep a bot api key handy. If not yet have it, please register a bot account to [@botfather](https://telegram.me/botfather).

### Get a bot API 
_Following steps taken from [telebot's](https://github.com/yukuku/telebot) readme_.

1. Message [@botfather](https://telegram.me/botfather) with the following text: `/newbot`  
   If you don't know how to message by username, click the search field on your Telegram app and type `@botfather`, you should be able to initiate a conversation.  
Be careful not to send it to the wrong contact, because some users has similar usernames to `botfather`.
   
   ![botfather initial conversation](http://i.imgur.com/pGOtOcj.png)

2. [@botfather](https://telegram.me/botfather) replies with:
  > Alright, a new bot. How are we going to call it? Please choose a name for your bot.

3. Type whatever name you want for your bot.

4. [@botfather](https://telegram.me/botfather) replies with:
  > Good. Now let's choose a username for your bot. It must end in \`bot\`. Like this, for example: TetrisBot or tetris_bot.

5. Type whatever username you want for your bot, minimum 5 characters, and must end with `bot`.  
For example: `whateversamplebot` 

6. [@botfather](https://telegram.me/botfather) replies with:

  > Done! Congratulations on your new bot. You will find it at telegram.me/whateversamplebot. You can now add a description, about section and profile picture for your bot, see /help for a list of commands.

  > Use this token to access the HTTP API:  
    <b>123456789:AAG90e14-0f8-40183D-18491dDE</b>

  > For a description of the Bot API, see this page: https://core.telegram.org/bots/api
    
7. Note down the 'token' mentioned above.

8. Type `/setprivacy` to [@botfather](https://telegram.me/botfather).

   ![botfather later conversation](http://i.imgur.com/ZrRdaa0.png)

9. [@botfather](https://telegram.me/botfather) replies with:
  > Choose a bot to change group messages settings.

10. Type `@whateversamplebot` (change to the username you set at step 5 above, but start it with `@`) or click the button with your bots name in it.

11. [@botfather](https://telegram.me/botfather) replies with:

  > 'Enable' - your bot will only receive messages that either start with the '/' symbol or mention the bot by username.  
    'Disable' - your bot will receive all messages that people send to groups.  
    Current status is: ENABLED
    
12. Type `disable` or click the `Disable` button to let your bot receive all messages sent to a group. This step is up to you actually.

13. [@botfather](https://telegram.me/botfather) replies with `Success! The new status is: DISABLED. /help`

