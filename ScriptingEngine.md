<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptingEngine

**Extends:** [Reference](../Reference)

## Description

This class contains all the functionality required to perform
full rules enforcement on any card.

The automation is based on Tasks. Each "task" performs a very specific
manipulation of the board state, based on using existing functions
in the object manipulated.
Therefore each task function provides effectively a text-based API

This class is loaded by each card invidually, and contains a link
back to the card object itself

## Property Descriptions

### custom

```gdscript
var custom: CustomScripts
```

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

Task for rotating cards

Requires the following keys:
* "degrees": int

### flip\_card

```gdscript
func flip_card(card, script: Dictionary) -> void
```

Task for flipping cards

Requires the following keys:
* "set_faceup": bool

### move\_card\_to\_container

```gdscript
func move_card_to_container(card, script: Dictionary) -> void
```

Task for moving to other containers

Requires the following keys:
* "container": CardContainer

### move\_card\_to\_board

```gdscript
func move_card_to_board(card, script: Dictionary) -> void
```

## Signals

- signal scripts_completed(): Emitted when all scripts have finished running
