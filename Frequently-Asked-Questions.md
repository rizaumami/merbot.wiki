1. [Error 400](#error-400)
1. [Can't Connect With Redis install/configure it!](#cant-connect-with-redis-installconfigure-it)
1. [I have read the wiki, but ... I still confused ...](#i-have-read-the-wiki-but--i-still-confused-)

***

#### Error 400
> hi...when I send !id in chat or pv get this error :  
```
Error 400.  
What ever that's mean...  
```  
why ?

Merbot uses bot API as a companion to send pre-formatted (**bold**, _italic_ and `monospace` font) message.  Error 400 indicated that the bot requests was malformed, not as what expected by telegram API server. 
 
This bot API sometimes failed to sent messages because:
- the message contain non-ascii string
- the bot API is not in same group with the requester
- requester didn't initiate a communication with the bot API.

***

#### Can't Connect With Redis install/configure it!

`merbot` uses [redis](http://redis.io/) as a simple database to store ban, flood control, kick control, etc..  

`Can't Connect With Redis install/configure it!` means that the bot unable to connect to redis server.  
Make sure you've installed it, if you didn't, just do: `sudo apt install redis-server`.  
If `redis-server` is already installed, then the problem caused by its service is not started yet. Start the redis server by doing `sudo service redis-server start`.

***

#### I have read the wiki, but ... I still confused ...

Yeah, my english is not that good, and writing a good documentation is hard.  
I prefer you to raise a github issue for your trouble with `merbot`. But, if that's not your 'thing', then please head to [`merbot`s development group](https://telegram.me/joinchat/AfB26wGZCneNyiS2qrYBxQ) and ask your question there.  
But, I wont guarantee that I have the answer ...