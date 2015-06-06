##Flags

Grundstein allows to set individual flags on each claim or chunk. These flags can also be globally configured in the `settings.yml`. 


####Basic usage
| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
|/gs flag \<flag\> \<value\> [radius\|all]| gs.flag.* | Sets/edits a flag on the chunk you are standing on **or** all claimed chunks within the given radius **or** all your claims |




####Flag Values
| Type | Possible values | Explanation | 
|-----------------|-----------------|-----------------|
| Boolen | TRUE\|FALSE | Simple on or off setting. |
| String | a-zA-Z0-9,.- | Can be an array of characters like a sentence. |



####Available Flags
| Flag | Permission | Value | Purpose | Example |
|-----------------|-----------------|-----------------|-----------------|-----------------|
| pvp | gs.flag.pvp | Boolean | Toggle PVP | /gs flag pvp false all | 
| greeting | gs.flag.greeting | String | Sets an individual greeting | /gs flag greeting Hello World |
| greeting | gs.flag.farewell | String | Sets an individual farewell message |/gs flag farewell I will miss you |
