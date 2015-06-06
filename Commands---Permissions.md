##Commands and permissions

**Notes:** 
- If a radius can provided to a command you need to state it in blocks. Will be rounded to the next chunk.
- `.others` permission nodes are admin bypasses.
- \< \> must be stated in order to use the command properly
- \\[ \] are optional.
- \[\< \>\] contains needed as well as optional parameters. Check description for details.

| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
|/gs flag \<flag\> \<value\> [radius\|all] | gs.flag.* | Sets/edits a flag on the chunk you are standing on **or** all claimed chunks within the given radius **or** all your claims |
| | gs.flag.*.others | Allows to do that on any claim |
|/gs info [player] | gs.info | Show information about the current claim like coordinates, added/trusted/denied users and flags |
| | gs.info.others | Allows to provide a player name to see generic information about the player like number of claims |
| /gs show | gs.show | Highlights the corners of the current chunk and all chunks you own that are connected to it|
| | gs.show.others | Allows to highlight chunks owned by any player |
| /gs add \<name\> [radius\|all] | gs.add | Add a player to your current chunk **or** your claims within given radius **or** all your claims so he can place and break blocks, access chests... |
| | gs.add.others | Allows to add players to any chunks |
| /gs trust \<name\> [radius\|all] | gs.trust | Add a player to your current chunk **or** your claims within given radius **or** all your claims and grant him further privileges like edition flags and add/remove other players |
| | gs.trust.others | Allows to do that on any claim |
| /gs remove \<name\> [radius\|all] | gs.remove | Remove a player from your current chunk **or** your claims within given radius **or** all your claims |
| | gs.remove.others | Allows to do that on any claim |
| /gs deny \<name\> [radius\|all] | gs.deny | Denies a player to access your current chunk **or** your claims within given radius **or** all your claims. Also prevents use of Enderpearl |
| | gs.deny.others | Allows to do that on any claim |
| /gs protect [radius] | gs.protect | Protects the current chunk or an amount of chunks within given radius. Depending on configuration the player needs to provide enough protection blocks or funds to complete request. |
| /gs unprotect [radius\|all] |	gs.unprotect | Unclaims your current chunk **or** your claims within given radius **or** all your claims |
| | gs.unprotect.others | Allows to do that on any claim |
| /gs setowner \<name\> [radius\|all] | gs.setowner | Transfers the ownership of your current chunk **or** your claims within given radius **or** all your claims to another player |
| | gs.setowner.others | Allows to do that on any claim |
| /gs help [topic] [page] | gs.help | Show help messages depending on players permissions. For some topics are further explanations available |
| /gs list [name\|radius] [value] | gs.list | List your own claims **or** from another player **or** within a given radius |
| | gs.list.others | Allows to use the [name] parameter |
| | gs.list.radius | Allows to use the [radius] parameter |
| /gs weanywhere | gs.weanywhere | Allows using WorldEdit everywhere. Also depends on `gs.bypass.claim` to build on others claims. Disabled by default, also see `gs.bypass.we` |


#####Disputes and dispute management
| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
| /gs dispute \<message\> | gs.dispute | Reports a claim to a staff member with the provided reason|
| /gs md \<tp\|close\|ban\|unban\|purge\|list\> \[\<number\|player\|days\|page\>\] [message] | gs.md.* | *Manage disputes*|
| Further details: | - | - |
| /gs md list \[page\] | gs.md.list | List all open disputes |
| /gs md tp \<number\> | gs.md.tp | Teleports to a given dispute number, see `/gs md list` |
| /gs md close \<number\> \[message\] | gs.md.close | Close dispute with an optional reason. |
| /gs md ban \[player\] | gs.md.ban | List players banned from disputes **or** ban given playername from disputes. |
| /gs md unban \[player\] | gs.md.unban | List players banned from disputes **or** unban given playername from disputes. |
| /gs md purge \<days\> | gs.md.purge | Purge all closed disputes older than given number of days. Use `-1` do purge **ALL** disputes including open ones. |

###Console only commands
#####Trim world
| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
| gs trim \<worldname\> [radius] | - | Trim unused chunks from a world. Radius gives the amount of chunks around claimed areas which NOT should be trimmed. If no radius is given a default value of, 12 chunks will be used. Do not use when using WorldBorder! |
| gs trim confirm | - | Security question |
| gs reload | gs.reload | Reloads all config and translation files |

#####Purging specific chunks
**Note:** Will probably revised some day!

| Command | Permission | Purpose |
|-----------------|-----------------|-----------------|
| gs purge \<user\|coord\|world\|days\> \<value\> [anothervalue] [regen] | - | Purges chunks as defined |
| gs purge confirm | - | Security question |

The purging command is very complex, so here are a few examples for proper usage.

| Command | Purpose |
|-----------------|-----------------|
| gs purge user Empire92 regen | Remove and regen all chunks of Empire92 |
| gs purge coord grundsteinworld 41;-16:5 | Will unclaim all claims in *grundsteinworld* at chunk *x41 z-16* with radius of *5* chunks |
| gs purge world grundsteinworld | Remove all protections from world *grundsteinworld* but does not regenerate them |
| gs purge days grundsteinworld 30 regen | Purge and regenerate all chunks in *grundsteinworld* of all players that have not been online for *30* days |


##Permission nodes which are not related to any command
| Permission | Purpose |
|-----------------|-----------------|
| gs.place | Allows to place manuell protection blocks. Needed for example to disallow auto claim and use blocks only. See `gs.protect` |
| gs.bypass.deny | Allow players to enter denied areas |
| gs.bypass.notify | Do not notify claim owners on entering if notify flag has been set |
| gs.bypass.pvp | Allows to use PVP even the pvp flag has been set to deny |
| gs.bypass.we | Allow WorldEdit everywhere at all |
| gs.bypass.claim | Can build in area without being owner, add or trust |