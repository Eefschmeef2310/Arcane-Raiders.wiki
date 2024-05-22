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

## Online Multiplayer
The P2P multiplayer is implemented in `res://multiplayer/serverBrowser/serverBrowser.gd`
It should be noted that GodotSteam handles the creating the connection between players but once it is established all netcode is handed over to Godot's inbuilt multiplayer systems 
### Creating Lobbies
```gdscript
var peer = SteamMultiplayerPeer.new()
---
peer.create_lobby(SteamMultiplayerPeer.LOBBY_TYPE_PUBLIC)
multiplayer.multiplayer_peer = peer
```
### Joining Lobbies
```gdscript
peer.connect_lobby(id)
multiplayer.multiplayer_peer = peer
```
### Leaving Lobbies
Leaving lobbies is one of the few poorly explained things in the official Godot documentation. In order to properly leave it is important to set the `multiplayer.multiplayer_peer` to a new `OfflineMultiplayerPeer` object rather than null.
> Setting `multiplayer_peer` to null causes Local mode to break as the game continues trying to get the peer id from a null value
```gdscript
multiplayer.multiplayer_peer = OfflineMultiplayerPeer.new()
```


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
Steam also provides systems for managing a range of different controller types AND potentially translating any controller to something supported by our game. In addition it may allow us to use more advanced controller features like lightbar support and haptic feedback
- Ethan is working on this at the moment, I will update the docs accordingly -tom

# Quiver Analytics [(Website)](https://quiver.dev/analytics/)
Quiver is an analytics service for Godot, It is currently implemented in the project but not in use

**Service Limitation:** Quiver only allows us to submit 10'000 events for free, because of this we must ensure we dont send excessive requests to the service
```gdscript
Analytics.add_event(event_name, properties) # Basic event syntax
Analytics.add_event("Completed level", {"level": 2, "usedSpecialPower": false}) # real use example
```
Where `event_name` is a string and `properties` is an optional dictionary of key value pair

# Multiplayer Input
The [Multiplayer Input Addon](https://github.com/matjlars/godot-multiplayer-input) provides support for handling multiple unique input methods controlling the game at once in whatever configuration is needed 
```gdscript
# rather than using:
Input.is_action_pressed("jump")
# we are using:
MultiplayerInput.is_action_pressed(device, "jump")
```
## What is `device`?
`device` is an `int` representing the connected controller you are listening for
```
-2  : Any active controller/keyboard
-1  : Keyboard and mouse
0-7 : Up to 8 connected controllers
```

# Exporting
Since we are using a custom build of the engine we need to do some slightly different steps to properly export the game
- Export Templates - In the export settings the "Custom Templates" (Debug and Release) need to be set to the matching templates from the GodotSteam package, If you need them they are available alongside the download for the MultiplayerPeerBuild we are using: [Download GodotSteam MultiplayerPeerBuild](https://github.com/GodotSteam/GodotSteam/releases/tag/v4.8-mp)
- Steam API File - it is also important that the steam api file corresponding to the operating system you are exporting for is present next to the exported executable file
    - Windows: `steam_api64.dll`
    - Linux: `libsteam_api.so`
        - On Linux builds there is sometimes an issue where steam cant init with the app_id in the code and instead needs it to be put in an external file `steam_appid.txt` alongside the executable. This file should only have the app id and nothing else
    - Mac: ???
