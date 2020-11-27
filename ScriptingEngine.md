<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptingEngine

**Extends:** [Reference](../Reference)

## Description

This class contains all the functions required to perform
full rules enforcement on any card

Each function is effectively an API to call the various card functions
through a text-based definition

This class is loaded by each card invidually, and contains a link
back to the card object itself

## Property Descriptions

### running\_scripts

```gdscript
var running_scripts: Array
```

Contains a list of all the scripts still left to run for this card

### card\_owner

```gdscript
var card_owner
```

The card which owns this Scripting Engine.

## Method Descriptions

### \_init

```gdscript
func _init(owner) -> void
```

Sets the owner of this Scripting Engine

### run\_next\_script

```gdscript
func run_next_script() -> void
```

The main engine starts here. It populates an array with all the scripts
to execute, then goes one by one and sends them to the appropriate
functions

### rotate\_card

```gdscript
func rotate_card(card, script: Dictionary) -> void
```

Core script for rotating cards

Requires the following keys:
* "degrees": int

### flip\_card

```gdscript
func flip_card(card, script: Dictionary) -> void
```

Core script for flipping cards

Requires the following keys:
* "set_faceup": bool

### move\_card\_to\_container

```gdscript
func move_card_to_container(card, script: Dictionary) -> void
```

Core script for moving to other containers

Requires the following keys:
* "container": CardContainer

## Signals

- signal scripts_completed(): Emitted when all scripts have finished running
