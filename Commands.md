## Link a discord user to a summoner name
#### `[!link | !l] discord_user summoner_name`

Links a player's LoL account to their Discord account and adds them to the bot's database. If the player was already registered, it updates the player's names on both platforms.

**Parameters**
* `discord_user`: The player's Discord username.
* `summoner_name`: The player's League of Legends summoner name.

**Notes**
* Both accounts must exist.
* The player must be a member of the server which called in the bot.
* A player who was added previously cannot swap to another account.

## Create balanced teams from players in a channel
#### `[!balance | !b] (channel)`

Provides a suggestion for a balanced match between all players in the selected channel. If a channel name is not provided, the channel from which this command was called is used.

**Parameters**
* `channel`: The Discord channel where all the players are currently.

**Notes**
* A total of exactly 10 registered players **must** be in the team channels to calculate the teams.

## Record a match
#### `[!record | !r] (summoner_name)`

Records the results of an ongoing match played by the specified player and updates stat records and the ML model. If a summoner name is not provided, the discord player who called the command will be used instead.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's LoL account must exist.
* If no player is provided, the discord player who called the command needs to be added on the bot.
* Once the match is ongoing and before it is over, the bot will send a message making a prediction on its outcome.
* If a match is already being recorded it can't be readded.

## Get a player's stats
#### `[!stats | !s] (summoner_name)`

Returns a player's aggregated stats by summoner name. If a summoner name is not provided, the stats linked to the discord account which made the request are returned instead.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's account must exist.