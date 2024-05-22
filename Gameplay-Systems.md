# Castle Climb
Castle climb is the main "game manager esq" node. It manages the players, enemy spawning, floor generation and difficulty

Scene Structure:
![[Pasted image 20240520131530.png]]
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
 ![[Pasted image 20240520132029.png]] 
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
Currently the tower is quite hardcoded to a format shown in `castle_climb` ![[Pasted image 20240522131349.png]]
## Enemies
- `EnemyManager` Autoload - maintains a dictionary of all the available enemies 
# Entities
base entity class

## Players
Extends Entity, Players are managed through a number of scripts in the `res://moving_entities/player/` directory
- `player.gd` - manages player state, casting spells, dashing
	- Also manages death and reviving players, invincibility, and setting the device that controls the player 
- `player_input.gd` - manages player input from a variety of control schemes, passed to `player.gd` where it actually does things 
- ==`player_movement.gd` - unused script?, replaced by player_input.gd==
- `player_hurtbox.gd` - calls signals when entities collide with the player 
- `player_dash_trail.gd` - manages the trail that appears when the player dashes 
- `spell_direction.gd` - makes the spell indicator point in the direction the player is looking 

Networking player movement is done through a MutliplayerSyncroniser while spells, dashing and some other actions are done with `rpc()` calls in the `player.gd` script

# Audio
- `AudioManager` Autoload

# Netcode