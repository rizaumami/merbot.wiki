Returns todays prayer times from [http://muslimsalat.com](http://muslimsalat.com).  
This plugin using Muslim World League calculation method as default.

Command | Description
--------|-----------------
`!salat [area]` | Returns todays prayer times for that area

**Example**:  
`!salat Jakarta`  
Will return today salat time for Jakarta.

---

Command | Description
--------|-----------------
`!salat [method] [area]` | Returns todays prayer times for that area calculated by [method]

**Example**:  
`!salat 1 Surabaya`  
Will return today salat time for Surabaya using Egyptian General Authority of Survey method.

Available methods are:  
**1** = Egyptian General Authority of Survey  
**2** = University Of Islamic Sciences, Karachi (Shafi)  
**3** = University Of Islamic Sciences, Karachi (Hanafi)  
**4** = Islamic Circle of North America  
**5** = Muslim World League  
**6** = Umm Al-Qura  
**7** = Fixed Isha  

Further information: [http://praytimes.org/calculation](http://praytimes.org/calculation)

***

Salat plugin need an API key from [Muslim Salat](http://muslimsalat.com).  
- Get the key from http://muslimsalat.com/panel/signup.php  
- Add the key by manually editing `data/config.lua` or by issuing `!setapikey muslimsalat [muslimsalat_key]` command.
