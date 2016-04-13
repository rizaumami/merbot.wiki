The reason why is `merbot` must be accompanied by a Telegram bot API is because of message formatting.  
Formatted message (**bold**, _italic_ and `monospace` fonts) is lovely. Unfortunately, `telegram-cli` and normal accounts unable to send a formatted message.  
A kind of simple but also complicated way so `merbot` could send pretty message is by utilize a bot API to send formatted messages.  

Before proceed to deploy `merbot`, please keep a bot api key handy. If not yet have it, please register a bot account to [@botfather](https://telegram.me/botfather).

#### Get a bot API 

Steps below partially taken from [telebot](https://github.com/yukuku/telebot).

1. Message [@botfather](https://telegram.me/botfather) with the following text: `/newbot`  
   If you don't know how to message by username, click the search field on your Telegram app and type `@botfather`, you should be able to initiate a conversation.  
Be careful not to send it to the wrong contact, because some users has similar usernames to `botfather`.  
If you're using [Telegram Desktop](https://desktop.telegram.org/) or [Telegram Web](https://zhukov.github.io/webogram), just click [@botfather](https://telegram.me/botfather) words in this page.

2. [@botfather](https://telegram.me/botfather) replies with:
  > Alright, a new bot. How are we going to call it? Please choose a name for your bot.

3. Type whatever name you want for your bot. For example: `Merbot`.

4. [@botfather](https://telegram.me/botfather) replies with:
  > Good. Now let's choose a username for your bot. It must end in \`bot\`. Like this, for example: TetrisBot or tetris_bot.

5. Type whatever username you want for your bot. Bot username must adhere to the following rules: (1) at least five characters long, (2) only contain letters, digits and underscores, and (3) must end with `bot`. For example: `i_am_merbot` 

6. [@botfather](https://telegram.me/botfather) replies with:

  > Done! Congratulations on your new bot. You will find it at telegram.me/i_am_merbot. You can now add a description, about section and profile picture for your bot, see /help for a list of commands.

  > Use this token to access the HTTP API:  
    <b>123456789:AAG90e14-0f8-40183D-18491dDE</b>

  > For a description of the Bot API, see this page: https://core.telegram.org/bots/api

  ![conversation with botfather](https://raw.githubusercontent.com/rizaumami/merbot/gh-pages/img/register-bot-api/5.png)
    
7. Note down the 'token' mentioned above and **keep this key secret!**.  
Everyone with your API key can take full control of your bot. You can always revoke your bot token, but it's not fun.