## Link a summoner name to a discord user
`[!link | !l] summoner_name (discord_user)`

Links a player's LoL account to their Discord account. If the player was already linked, it updates the player's names for both platforms. If the Discord user is omitted then the discord account that made the request is used instead.

**Parameters**
* `summoner_name`: The player's League of Legends summoner name.
* `discord_user`: The player's Discord username.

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

Records an ongoing custom match played by the player specified. A maximum of 4 matches can be recorded at any given time. To free up slots for more matches you can either keep or discard existing recorded matches. If no summoner name is provided, the discord player who called the command will be used instead. That player must be linked on the bot.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* Recorded matches can be kept or discarded via the `!keep` or `!discard` commands respectively.
* The player's LoL account must exist.
* Before the match is over, the bot will send a message making a prediction on its outcome.
* Recorded matches cannot be re-added.

## List recorded matches
`[!l | !list]`

Shows the list of all recorded matches which have **not** been kept or discarded.

**Notes**
* This command shows the index number for each recorded match, which can be used for the `!keep` and `!discard` commands.

## Keep recorded matches
`[!k | !keep] (match_index)`

Keeps the stats and outcome for every match in the recorded matches list. Doing this removes the matches from the recorded matches list. If `match_index` is passed, then only the match with that index is kept instead.

**Parameters**
* `match_index`: The recorded match's index in the list of recorded matches. It can be obtained by invoking the `!list` command.

**Notes**
* **Once a match is kept it's stats and outcome are saved forever**.

## Discard recorded matches
`!discard (match_index)`

Discards **the entire list of recorded matches for that server**. If `match_index` is passed, then only the match with that index is discarded instead. Use cautiously.

**Parameters**
* `match_index`: A recorded match's index in the list of recorded matches. It can be obtained by invoking the `!list` command.