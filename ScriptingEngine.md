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
func _init(owner, target) -> void
```

Sets the owner of this Scripting Engine

### run\_next\_script

```gdscript
func run_next_script() -> void
```

The main engine starts here. It populates an array with all the scripts
to execute, then goes one by one and sends them to the appropriate
functions

### rotate\_self

```gdscript
func rotate_self(args) -> void
```

Rotates the owner of this Scripting Engine the specified degrees

### rotate\_target

```gdscript
func rotate_target(args) -> var
```

Targets a card to rotate the specified degrees

### flip\_self

```gdscript
func flip_self(args) -> void
```

Flips face-up or -down the owner of this Scripting Engine

### flip\_target

```gdscript
func flip_target(args) -> var
```

Targets a card to Flip face-up or -down

### move\_self\_to\_container

```gdscript
func move_self_to_container(args) -> void
```

Moves the owner of this Scripting Engine to a different container

### move\_target\_to\_container

```gdscript
func move_target_to_container(args) -> var
```

Targets a card to move to a different container