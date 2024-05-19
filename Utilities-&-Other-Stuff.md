# Steam

## Basic Configuration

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