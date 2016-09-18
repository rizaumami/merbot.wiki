Returns the NASA Atronomy Picture of the Day.

Command | Description
--------|-----------------
`!apod` | Returns the Astronomy Picture of the Day.
`!apodhd` | Returns the Astronomy Picture of the Day in High Definition.
`!apodtext` | Returns the explanation of the Astronomy Picture of the Day.
`!apod [date]` | Returns the Astronomy Picture of the Day for the `date`.
`!apodhd [date]` | Returns the Astronomy Picture of the Day for the `date` in High Definition.
`!apodtext [date]` | Returns the explanation of the Astronomy Picture of the Day for the `date`.

`date` must be in `YYYY-MM-DD` format.  

**Example**:  
`!apodtext 2003-02-01`

***

APOD plugin need [NASA API](http://api.nasa.gov) from [NASA](https://en.wikipedia.org/wiki/NASA).  
- Get the key from [http://api.nasa.gov](http://api.nasa.gov)  
- Add the key by manually editing `config.lua` or by issuing `!setapikey nasa_api [nasa_api_key]` command.