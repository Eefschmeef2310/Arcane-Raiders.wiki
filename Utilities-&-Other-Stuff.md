# Steam 
To integrate with the Steam API we are using the [GodotSteam](https://godotsteam.com/) library

## Basic Configuration
The setup and configuration of the Steam API is done withing the `res://multiplayer/steamManager/steamManager.gd` file

### Live Mode
the constant boolean `live_mode` allows you to switch the program between two different steam app id's each has benefits and drawbacks 
- `live_mode = true`: The game runs with our own app id: `2899410` 
    - This enables all features: Multiplayer, Achievements, Leaderboards, Stats and Steam Controllers 
    - Drawback: Players bust "own" a key for the game to be able to connect to steam
- `live_mode = false`: The game runs with the debug app id "Spacewar": `480`
    - Every steam account secretly owns this game which means that its the easiest way to test the game with those outside our group
    - Drawback: because we cant configure Spacewar in Steamworks most of the features are disabled and/or can cause issues (Achievements, Leaderboards, Stats and Steam Controllers )

## Multiplayer

## Achievements
Unlocks the provided achievement for the client’s account
```gdscript
SteamManager.upload_acheivement(acheievement_name : String) 
```

## Leaderboards
```gdscript
SteamManager.upload_leaderboard(score, keep_best, details, handle)
```
`score` - the score itself to be uploaded (ie, score, floor reached)
`keep_best : bool` - should the player's high score only update if it's higher than their previous one?
`details` - extra integers which we can use for 'basically anything'
`handle` - name of the leaderboard to apply this score to

## Stats
Stats may be int’s or float’s, they are tracked per player and can be used alongside achievements - (ie to unlock something when player does something x amount of times)
```gdscript
SteamManager.upload_stat_int(stat_name : String, stat_value : int)
SteamManager.upload_stat_float(stat_name : String, stat_value : float)

SteamManager.download_stat_int(stat_name : String) -> int
SteamManager.download_stat_float(stat_name : String) -> float
```

## Steam Input

# Quiver Analytics [(Website)](https://quiver.dev/analytics/)
Quiver is an analytics service for Godot, It is currently implemented in the project but not in use

**Service Limitation:** Quiver only allows us to submit 10'000 events for free, because of this we must ensure we dont send excessive requests to the service
```gdscript
Analytics.add_event(event_name, properties) # Basic event syntax
Analytics.add_event("Completed level", {"level": 2, "usedSpecialPower": false}) # real use example
```
Where `event_name` is a string and `properties` is an optional dictionary of key value pair

# Multiplayer Input

# Exporting
- Export templates
- steam api file
## Windows
## Linux
- appid file
## Mac?