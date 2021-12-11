## Link a discord user to a summoner name
`[!link | !l] discord_user summoner_name`

Links a player's LoL account to their Discord account. If the player was already linked, it updates the player's names on both platforms.

**Parameters**
* `discord_user`: The player's Discord username.
* `summoner_name`: The player's League of Legends summoner name.

**Notes**
* Both accounts must exist.
* The player must be a member of the server which called in the bot.
* A player who was added previously cannot swap to another account.

## Get a player's stats
`[!stats | !s] (summoner_name)`

Returns a player's aggregated stats by summoner name. If a summoner name is not provided, the stats linked to the discord account which made the request are returned instead.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's account must exist.

## Create balanced teams from players in a channel
`[!balance | !b] (channel)`

Provides a suggestion for a balanced match between all players in the selected channel. If a channel name is not provided, the channel from which this command was called is used.

**Parameters**
* `channel`: The Discord channel where all the players are currently.

**Notes**
* A total of exactly 10 registered players **must** be in the team channels to calculate the teams.

## Record an ongoing match
`[!record | !r] (summoner_name)`

Records an ongoing custom match played by the player specified. Recorded matches can be kept or discarded via the `!keep` or `!discard` commands respectively.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's LoL account must exist.
* If no summoner name is provided, the discord player who called the command will be used instead. That player must be linked on the bot.
* Before the match is over, the bot will send a message making a prediction on its outcome.
* Recorded matches cannot be re-added.

## Show the list of recorded matches
`[!l | !list]`

Shows the list of all recorded matches which have **not** been kept or discarded.

**Notes**
* This command shows the index number for each recorded match, which can be used for the `!keep` and `!discard` commands.

## Keep a match
`[!k | !keep] (match_index)`

Keeps the stats and outcome for a recorded match for the server where this command is invoked. Doing this removes the match from the recorded matches list.

**Parameters**
* `match_index`: The recorded match's index in the list of recorded matches. It can be obtained by invoking the `!list` command.

**Notes**
* **Once a match is kept it's stats and outcome are saved forever**.
* If no match index is provided, then the entire list of recorded matches for that server is kept instead.

## Discard a match
`!discard (match_index)`

Discards a recorded match from the server's list where this command is invoked.

**Parameters**
* `match_index`: The recorded match's index in the list of recorded matches. It can be obtained by invoking the `!list` command.

**Notes**
* If no match index is provided, then **the entire list of recorded matches for that server is discarded instead**. Use cautiously.