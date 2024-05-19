# Steam 
To integrate with the Steam API we are using the [GodotSteam](https://godotsteam.com/) library

## Basic Configuration
The setup and configuration of the Steam API is done withing the `res://multiplayer/steamManager/steamManager.gd` file
### `live_mode`
the constant boolean `live_mode` allows you to switch the program between two different steam app id's each has benefits and drawbacks 
- `live_mode = true`: The game runs with our own app id: `2899410` 
    - This enables all features: Multiplayer, Achievements, Leaderboards, Stats and Steam Controllers 
    - Drawback: Players bust "own" a key for the game to be able to connect to steam
- `live_mode = false`: The game runs with the debug app id "Spacewar": `480`
    - Every steam account secretly owns this game which means that its the easiest way to test the game with those outside our group
    - Drawback: because we cant configure Spacewar in Steamworks most of the features are disabled and/or can cause issues (Achievements, Leaderboards, Stats and Steam Controllers )

## Multiplayer

## Achievements

## Leaderboards

## Stats

## Steam Input

# Quiver Analytics [(Website)](https://quiver.dev/analytics/)
Quiver is an analytics service for Godot, It is currently implemented in the project but not in use

**Service Limitation:** Quiver only allows us to submit 10'000 events for free, because of this we must ensure we dont send excessive requests to the service
```gdscript
Analytics.add_event(event_name, properties) # Basic event syntax
Analytics.add_event("Completed level", {"level": 2, "usedSpecialPower": false}) # real use example
```

# Multiplayer Input

# Exporting
- Export templates
- steam api file
## Windows
## Linux
- appid file
## Mac?