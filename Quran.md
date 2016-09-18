Returns Al Qur'an verse from http://globalquran.com.

Command | Description
--------|-----------------
`!quran [verse number]` | Returns Qur'an verse by its number.
`!quran [verse number] [lang]` | Returns Qur'an verse and its translation.
`!quran [surah]:[ayah]` | Returns Qur'an verse by `surah` and `ayah` number.
`!quran [surah]:[ayah] [lang]` | Returns Qur'an verse and its translation by `surah` and `ayah` number.

`lang` is [ISO 639-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)

**Example**:  
- `!quran 123`
- `!quran 123 id`
- `!quran 12:1`
- `!quran 12:3 fa`

***

Qur'an plugin need an API key from [Global Qur'an](http://globalquran.com).  
- Get the key from http://globalquran.com/contribute/signup.php  
- Add the key by manually editing `data/config.lua` or by issuing `!setapikey globalquran [globalquran_key]` command.
