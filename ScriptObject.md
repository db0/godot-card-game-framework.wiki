<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptObject

**Extends:** [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Property Descriptions

### owner\_card

```gdscript
var owner_card: Card
```

The card which owns this Task

### subjects

```gdscript
var subjects: Array
```

The subjects is typically a `Card` object
in the future might be other things

### script\_name

```gdscript
var script_name: String
```

The name of the method to call in the ScriptingEngine
to implement this task

### script\_definition

```gdscript
var script_definition: Dictionary
```

Storage for all details of the task definition

### has\_init\_completed

```gdscript
var has_init_completed: bool
```

Used by the ScriptingEngine to know if the task
has finished processing targetting

### is\_valid

```gdscript
var is_valid: bool
```

If true if this task is valid to run.
A task is invalid to run if some filter does not match.

### requested\_subjects

```gdscript
var requested_subjects: int
```

The amount of subjects card the script requested to modify
We use this to compare against costs during dry_runs

### per\_engine

```gdscript
var per_engine
```

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, script: Dictionary) -> void
```

prepares the properties needed by the script to function.

### get\_property

```gdscript
func get_property(property: String, default = null)
```

Returns the specified property of the string.
Also sets appropriate defaults when then property has not beend defined.
A default value can also be passed directly, which is useful when
ScriptingEngine has been extended by custom tasks.

### count\_per <small>(static)</small>

```gdscript
func count_per(per_seek: String, script_owner: Card, per_definitions: Dictionary) -> int
```

## Signals

- signal completed_init(): Sent when the _init() method has completed
