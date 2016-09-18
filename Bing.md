Returns results from [Bing](https://en.wikipedia.org/wiki/Bing) safe search.  
5 results if in chat group and 8 results if by private message.

Command | Description
--------|-----------------
`!bing [query]`, `!b [query]` | Safe searches Bing and send results.
`!bing`, `!b` | When typed in reply, will safe searches Bing and send results. The query is the text in the replied message.
`!bingnsfw [query]`, `!bnsfw [query]` | Searches Bing and send results (include NSFW).
`!bingnsfw [query]`, `!bnsfw [query]` | When typed in reply, will searches Bing and send results (include NSFW). The query is the text in the replied message.

**Example**:  
`!b merbot telegram bot`

***

Bing plugin need [Bing Search API](https://datamarket.azure.com/dataset/bing/search) from [Microsoft](https://en.wikipedia.org/wiki/Microsoft).  
- Get it from [https://datamarket.azure.com/dataset/bing/search](https://datamarket.azure.com/dataset/bing/search)  
- Add the key by manually editing `data/config.lua` or by issuing `!setapikey bing [bing_api_key]` command.