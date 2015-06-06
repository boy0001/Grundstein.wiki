##Flags

Grundstein allows to set individual flags on each claim or chunk. These flags can also be globally configured in the `settings.yml`. 

| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
|/gs flag \<flag\> \<value\> [radius\|all]| gs.flag.* | Sets/edits a flag on the chunk you are standing on **or** all claimed chunks within the given radius **or** all your claims |



####Flag Values
| Type | Possible values | Explanation | Example |
|-----------------|-----------------|-----------------|-----------------|
| Boolen | TRUE\|FALSE | Simple on or off setting. | /gs flag pvp false all | 
| String | a-zA-Z0-9,.- | Can be an array of characters like a sentence. |

####Available Flags
| Flag | Permission | Value | Purpose |
|-----------------|-----------------|-----------------|-----------------|
| pvp | gs.flag.pvp | Boolean | Toggle PVP |
| greeting | gs.flag.greeting | String | /gs flag greeting Hello World |
| greeting | gs.flag.farewell | String | /gs flag farewell I will miss you |
