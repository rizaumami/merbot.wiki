**Error 400**  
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
