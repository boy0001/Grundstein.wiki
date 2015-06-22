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
| animal-kill | gs.flag.animal-kill | Boolean | Allows not added players to attack animals |/gs flag animal-kill true |
| use | gs.flag.use | Array | Allow not added players to interact with given blocks. Example will allow everyone to use woodbutton, stonebutton as well as birch doors. | /gs flag use 77,194,324 |
| invincible | gs.flag.invincible | Boolean | Sets invincibility to everyone who enters the region | /gs flag invincible false all |
| vehicle-place | gs.flag.vehicle-place | Boolean | Allow everyone to place minecarts and boats | /gs flag vehicle-place deny all|
| vehicle-destroy | gs.flag.vehicle-destroy | Boolean | Allow everyone to destroy minecarts and boats | /gs flag vehicle-destroy deny all|
| water-flow | gs.flag.water-flow | Boolean | Allows or denies water floating | /gs flag water-flow deny |
| lava-flow | gs.flag.lava-flow | Boolean | Allows or denies lava floating | /gs flag lava-flow deny |
| mob-spawning | gs.flag.mob-spawning | Boolean | Allow or denies mob spawning | /gs flag mob-spawning deny |





Todo:
- ice-melt
- ice-form
- vine-grow
- fly?
- gamemode
