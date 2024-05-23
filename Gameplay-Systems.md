# Game Manager 
`game_manager.gd` is mainly used to store global information to be accessed by other nodes, notable:
- Tracks the multiplayer mode which can be checked with `isLocal()` and `isOnline()` 
- Tracking connected controllers 
# Castle Climb
Castle climb is the main node for managing each run of the game. It manages the players, enemy spawning, floor generation and difficulty

Scene Structure:

[[https://i.imgur.com/bz9irIv.png]]
## Key Functions
### `setup_from_parent_multiplayer_lobby()`
- Called by the multiplayer lobby in `StartGame()` 
- Run on the host and, if its an online game, also all clients
- Populates castle climb with the data from the multiplayer lobby (animal, color, username (where applicable), device id (where applicable))
### `start_climb()`
- Called by the multiplayer lobby in `StartGame()` after `setup_from_parent_multiplayer_lobby()`
- Run by the host <u>only</u>
- Determines the amount of players and then immediately calls `start_next_floor()`
### `start_next_floor()`
- Run on the host <u>only</u>
- Increases room variable, Plays room transition
- Revives dead players
- decides what room to spawn and `spawn()`'s it on all clients 
- All of the spawn functions use `inject_data_to_current_room_node()` to feed in all the data the room needs to run since it manages key things like spawning and enemy management itself, See "Rooms" below
- `castle_climb` then tells the room node to `spawn_players()`
## CastleRoom
- Room nodes are responsible for setting themselves up based on the data they receive from `CastleClimb`, Currently the order of room setup is:
	1. Setting up the room gradient map
	2. Locking the room exit and switching battle music 
	3. The server spawns enemies from `EnemyManager` based on the difficulty settings from `castle_climb`
Other Functions:
- `spawn_players()` called by `castle_climb` to spawn players in the newly created room
- Keeps track of how many enemies remain through `_on_enemy_zero_health()`, if there are none left calls `on_floor_cleared()` which emits a signal and puts the music back to normal
- Reporting player deaths via signal
- Spawning and tracking spell pickups even though these are currently only present in shops
- Creating boss bars
- detecting when a player attempts to leave the room (emits signal)
### Boss Rooms
- Inherits `CastleRoom`
- Works very similarly to base class but tracks the boss state instead of enemies
### Shops
- Spawns spells in `spawn_spot`s
## PlayerData 
During the game all player variables are stored in `PlayerData` objects under the main `CastleClimb` node

[[https://i.imgur.com/ihhSRhy.png]] 
This class stores all the information the players need to track:
- Health
- Spells (+ spell state, cooldowns)
- Device ID (for local play)
- Peer ID (for online play)
- Player Character (Animal, Color)
## Spells
- `SpellManager` Autoload
	- Manages spells
	- creating reactions
### Spell Construction
Every spell is represented by a "spell string" of the syntax: `(element)-(type)`
```
Examples:
burn-proj_ball
frost-proj_spread
null-aoe_large
```
When a player attempts to cast a spell, the `SpellManager` autoload creates a `Spell` object based on the type and element provided from the spell string

The `SpellManager` is also responsible for handling reactions in the `get_reaction(element_1, element_2)`
## Tower Generation
The configuration of the tower is mostly managed by the inspector variables under "Sector Data" in the `castle_climb.tscn` scene.
- Total floors: The total amount of floors that will be in the tower, the "win room" is loaded when the current floor equals this value
- Shop floors: an array of ints, when the current floor matches one of these, a show will be spawned instead
- Boss floors: int array, like shop floors, randomly picks a boss floor to spawn when current floor matches something in this array
- Enemy sets: the enemy types that get spawned on each floor is dependent on the variable `enemy_types_per_floor` in the `castle_climb.gd` script (it is not shown in the inspector):
[[https://i.imgur.com/WLA9JTc.png]]

### Sectors
The tower is also divided into multiple "sectors", the start of each of these sectors can be set in the `sector_start_floors` array just like shop and boss floors. When one of these floors are reached, the sector increases. Currently these all align with shop rooms.
The sector is used to determine what gradient map to use on the level tilemap which are defined in `sector_gradient_maps` and `sector_gradient_saturations`
 
# Entities
`entity.gd` is the base entity class that other entities such as the player and enemies inherit from.
This class manages everything that is common to all entities such as;
- Tracking and managing health
- processing knockback/attraction
- processing elements - and checking for/creating reactions
## Players
Extends Entity, Players are managed through a number of scripts in the `res://moving_entities/player/` directory
- `player.gd` - manages player state, casting spells, dashing
	- Also manages death and reviving players, invincibility, and setting the device that controls the player 
- `player_input.gd` - manages player input from a variety of control schemes, passed to `player.gd` where it actually does things
- `player_hurtbox.gd` - calls signals when entities collide with the player 
- `player_dash_trail.gd` - manages the trail that appears when the player dashes 
- `spell_direction.gd` - makes the spell indicator point in the direction the player is looking 

Networking player movement is done through a `MutiplayerSyncroniser` while spells, dashing and some other actions are done with `rpc()` calls in the `player.gd` script
## Enemies
Base class: `EnemyEntity`, manages:
- Movement/Pathfinding
- Casting enemy spells/abilities/attacks 
- Dashing


Also Notable
- `EnemyManager` Autoload - maintains a dictionary of all the available enemies, used by `castle_climb` to manage spawning them
# Audio
- The `audio_manager.gd` autoload is a global used to manage all music and sound effects in the game 
- Notably it will seamlessly fade between tracks upon in game events - starting battle, ending battle, starting boss
- Audio settings save/load are implemented in `player_preference_manager.gd` 

# Netcode
There are two parts to the games netcode:
1. The GodotSteam implementation that creates the connections between players - This is detailed more [on the Utilities page](https://github.com/Eefschmeef2310/Arcane-Raiders/wiki/Utilities-&-Other-Stuff#online-multiplayer)
2. The inbuilt Godot multiplayer system that works once the players are connected - this will be detailed below:

## Godot Multiplayer System

### RPC()
Once you are connected to other players you gain the ability to use special `rpc()` functions. This allows you to make code that can be setup to only be callable from the host, or a variety of other configurations. The annotation is placed above any function and can take a variety of arguments:
```gdscript
@rpc(mode, sync, transfer_mode)
func your_function_goes_here():
	print("Hiiii")
```

`mode`:
- `"authority"`: Only the multiplayer authority (the server) can call remotely.
- `"any_peer"`: Clients are allowed to call remotely. Useful for transferring user input.
`sync`:
- `"call_remote"`: The function will not be called on the local peer.
- `"call_local"`: The function can be called on the local peer. Useful when the server is also a player.
`transfer_mode`:
- `"unreliable"` Packets are not acknowledged, can be lost, and can arrive at any order.
- `"unreliable_ordered"` Packets are received in the order they were sent in. This is achieved by ignoring packets that arrive later if another that was sent after them has already been received. Can cause packet loss if used incorrectly.
- `"reliable"` Resend attempts are sent until packets are acknowledged, and their order is preserved. Has a significant performance penalty.
### Authority
Using `multiplayer_authority` is a very good way of setting the ownership of nodes to each player so that the can only control their own and not other players!
- Checking authority: `is_multiplayer_authority()`
- Setting authority: `set_multiplayer_authority(peer_id)`
> The id of the current client can be obtained with `multiplayer.get_unique_id()`
### Checking if you're the server
If something should only be run on the server `multiplayer.is_server()` can be used to check if you are the host

--- 

Further godot multiplayer documentation is available here: https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html , Note there are [some exceptions such as leaving lobbies](https://github.com/Eefschmeef2310/Arcane-Raiders/wiki/Utilities-&-Other-Stuff#leaving-lobbies) to the advice on this page
## Our Usage
In Arcane Raiders rpc functions and normal functions are used selectively such that the server makes all of the "decisions" such as picking the seed, picking what map to spawn and picking what enemies to spawn. Then these "decisions" are sent to the peers where they are processed, here are some key examples:


- `lobbyCardManager.gd` - 
    - `setValues()` - can be called by anyone and runs on everyone, used to tell everyone what a player has changed their lobby selections to
    - `resendValues()` - almost identical to `setValues()`, used to send updates to everyone when things haven't changed but the data is needed anyway. For example: when a new player joins the lobby they need to be told what everyone else is set to
    - `UpdateDisplay()` - is only run locally to update the display of all the player cards to match the choices learnt in `setValues()` and `resendValues()`
- `castle_climb.gd` 
    - `setup_from_parent_multiplayer_lobby()` is setup to only be callable on the host but runs on all the clients so that they all load the data from their own version of the multiplayer lobby (rather than sending *all* of the data from the lobby over the network, if everything's gone well this should be redundant since the lobby should be in sync for all players)
    - `start_next_floor()` uses an `is_multiplayer_authority()` check so that it only runs on the host. Makes all the decisions about what the next room to spawn is then uses a  `MultiplayerSpawner` to spawn it on all the peers  