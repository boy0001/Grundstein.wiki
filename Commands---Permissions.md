##Commands and permissions

**Notes:** 
- If a radius can provided to a command you need to state it in blocks. Will be rounded to the next chunk.
- `.others` permission nodes are admin bypasses.

| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
|/gs flag <flag> <value> [radius\|all] | gs.flag.* | Sets/edits a flag on the chunk you are standing on **or** all claimed chunks within the given radius **or** all your claims |
| | gs.flag.*.others | Allows to do that on any claim |
|/gs info [player] | gs.info | Show information about the current claim like coordinates, added/trusted/denied users and flags |
| | gs.info.others | Allows to provide a player name to see generic information about the player like number of claims |
| /gs show | gs.show | Highlights the corners of the current chunk and all chunks you own that are connected to it|
| | gs.show.others | Allows to highlight chunks owned by any player |
| /gs add <name> [radius\|all] | gs.add | Add a player to your current chunk **or** your claims within given radius **or** all your claims so he can place and break blocks, access chests... |
| | gs.add.others | Allows to add players to any chunks |
| /gs trust <name> [radius\|all] | gs.trust | Add a player to your current chunk **or** your claims within given radius **or** all your claims and grant him further privileges like edition flags and add/remove other players |
| | gs.trust.others | Allows to do that on any claim |
| /gs remove <name> [radius\|all] | gs.remove | Remove a player from your current chunk **or** your claims within given radius **or** all your claims |
| | gs.remove.others | Allows to do that on any claim |
| /gs deny <name> [radius\|all] | gs.deny | Denies a player to access your current chunk **or** your claims within given radius **or** all your claims. Also prevents use of Enderpearl |
| | gs.deny.others | Allows to do that on any claim |
| /gs protect [radius] | gs.protect | Protects the current chunk or an amount of chunks within given radius. Depending on configuration the player needs to provide enough protection blocks or funds to complete request. |

protect	gs.protect #others doesn’t make much sense here
/gs protect [radius]
Protect a single chunk (auto mode)
Protect an area (auto mode)

unprotect	gs.unprotect
		gs.unprotect.others
/gs unprotect [radius|all]
Unprotect current chunk or chunks within given radius X or all

setowner	gs.setowner
		gs.setowner.others
/gs setowner <name> [radius|all]
Transfers ownership of an area
Transfer ownership of claims within given radius X
Transfer ownership of ALL your claims

help		gs.help
		gs.help.all #show all help entries even user does not have all permission? 
probably useless.
/gs help [topic] [page] # e.g. 2, 3 ….
List commands that you have access to
Provide further details on each command if available



purge	due console use no permission required
gs purge <user|coord|world|days> <value> [anothervalue] [regen]
gs purge confirm #security question!
gs purge user Empire92 regen #Remove and regen all chunks of Empire92
gs purge coord grundsteinworld 41;-16:5 #will unclaim all claims in grundsteinworld at chunk x41z-16 with radius of 5 chunks
gs purge world grundsteinworld #remove all protections from world grundsteinworld but does not regenerate them
gs purge days grundsteinworld 30 regen #Purge/regen all chunks in grundsteinworld of playser that haven been online for 30 days
Console only
Purge expired claims
Purge claims by a user
Purge claims in an area
Purge claims in a world
Option to remove and regen
Option to remove and not regen
I think the syntax of purge needs to be enhanced. Very confusing.

trim	due console use no permission required
gs trim <worldname> [radius]
gs trim confirm #security question!
Trim chunks from world
Radius gives the amount of chunks around claimed areas which NOT should be trimmed. If no radius is given a default value of, whatever, 12 chunks will be used.
Console only?

list		gs.list
		gs.list.others
		gs.list.radius #check which players have claims in a given radius
/gs list [name|radius] [value]
List own claims
List players claims
List claims in area

dispute:	gs.dispute
/gs dispute <message>
Dispute an “Area”
Admins will have a queue that will notify them of any disputes
Maybe hook into well known ticket systems like petitions? If present. Maybe, low priority though. 


weanywhere	gs.weanywhere
/gs weanywhere
Toggle use of WorldEdit within areas owned by other players. Disabled by default if gs.bypass.we is not set



##Permission nodes which are not related to any command
gs.place
Allows to place manuell protection blocks
Needed for example to disallow auto claim and use blocks only
See gs.protect

gs.bypass.deny
Allow players to enter denied areas

gs.bypass.notify
Do not notify claim owners on entering if notify flag has been set (vanish…)

gs.bypass.pvp
Allows to use PVP even the pvp flag has been set to deny (maybe some kids like this to troll their players …)

gs.bypass.we
Allow WorldEdit everywhere at all

gs.bypass.claim
Can build in area without being owner, add or trust