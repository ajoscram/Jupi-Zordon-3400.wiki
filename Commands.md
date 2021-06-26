## Link a discord user to a summoner name
#### `[!player| !p] discord_user summoner_name`

Links a player's LoL account to their Discord account and adds them to the bot's database. If the player was already registered, it updates the player's names on both platforms.

**Parameters**
* `discord_user`: The player's Discord username.
* `summoner_name`: The player's League of Legends summoner name.

**Notes**
* Both accounts must exist.
* The player must be a member of the server which called in the bot.
* A player who was added previously cannot swap to another account.

## Get or set the team channels for the server
#### `[!channels | !c] (team_channel_1 team_channel_2)`

If no channel names are provided, returns the currently saved team channel names. Otherwise, sets the voice channels used by other commands on this bot to the provided channel names.

**Parameters**
* `team_channel_1`: The first team's voice channel name.
* `team_channel_2`: The second team's voice channel name.

**Notes**
* Both channel names must correspond to existing voice channels in the server.
* The command fails if it is provided a single channel name.

## Balance existing teams
#### `[!balance | !b]`

Provides a suggestion for a balanced 5v5 match between all players in the team channels.

**Notes**
* A total of exactly 10 players **must** be in the team channels to calculate the teams.

## Predict a match outcome
#### `[!predict | !p]`

Calculates the probability of winning for each team on the team channels, based on the players' previous records.

**Notes**
* A total of exactly 5 players **must** be in each team channel to calculate the team's probability of winning.

## Record a match
#### `[!record | !r] (summoner_name)`

Records the results of an ongoing match played by the specified playerand updates stat records and the ML model. If a summoner name is not provided, the discord player who called the command will be used instead.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's LoL account must exist.
* If no player is provided, the discord player who called the command needs to be added on the bot.

## Get a player's stats
#### `[!stats | !s] (summoner_name)`

Returns a player's aggregated stats by summoner name. If a summoner name is not provided, the stats linked to the discord account which made the request are returned instead.

**Parameters**
* `summoner_name`: The player's summoner name to look up.

**Notes**
* The player's account must exist.