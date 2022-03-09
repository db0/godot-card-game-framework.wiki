<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# GameStats

**Extends:** [Reference](../Reference)

## Description

This class handles submitting game stats
to a [CGF-Stats](https://github.com/db0/CGF-Stats) instance
It requires CFConst.STATS_URI and CFConst.STATS_PORT to be set
And the game name in the Project > Settings should match the
game name set when running CGF-Stats.

## Property Descriptions

### game\_uuid

```gdscript
var game_uuid: String
```

Stores the unique id for this match. It is used to submit final results

### thread

```gdscript
var thread: Thread
```

Stores the unique id for this match. It is used to submit final results

## Method Descriptions

### \_init

```gdscript
func _init(deck)
```

Initiates the game stats for this game as soon as this object is instanced

### complete\_game

```gdscript
func complete_game(game_data)
```

Submits results of the game (victory/defeat etc) to the CFG-Stats

### call\_api

```gdscript
func call_api(userdata)
```

Handles calling CGF-Stats for all request types.