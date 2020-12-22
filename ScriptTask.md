<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptTask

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

### trigger

```gdscript
var trigger: Card
```

The card which triggered this Task.

It is typically `"self"` during manual execution,
but is `"another"` card during signal-based execution

### subjects

```gdscript
var subjects: Array
```

The subjects is typically a `Card` object
in the future might be other things

### task\_name

```gdscript
var task_name: String
```

The name of the method to call in the ScriptingEngine
to implement this task

### properties

```gdscript
var properties: Dictionary
```

Storage for all details of the task definition

### signal\_details

```gdscript
var signal_details: Dictionary
```

Stores the details arg passed the signal to use for filtering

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

### is\_accepted

```gdscript
var is_accepted: bool
```

If true if this task has been confirmed to run by the player
Only relevant for optional tasks (see [SP](SP).KEY_IS_OPTIONAL)

### stored\_integer

```gdscript
var stored_integer: int
```

This is passed from the [ScriptingEngine](ScriptingEngine) and it stores a value retrieved
using an ask_integer task. This might be used in this task
when retrieving subjects if [SP](SP).VALUE_RETRIEVE_INTEGER is used.

### requested\_subjects

```gdscript
var requested_subjects: int
```

The amount of subjects card the script requested to modify
We use this to compare against costs during dry_runs

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, script: Dictionary, prev_subjects: Array, cost_dry_run: bool, sceng_stored_int) -> var
```

prepares the properties needed by the task to function.

### get\_property

```gdscript
func get_property(property: String, default = null)
```

Returns the specified property of the string.
Also sets appropriate defaults when then property has not beend defined.
A default value can also be passed directly, which is useful when
ScriptingEngine has been extended by custom tasks.

## Signals

- signal completed_init(): Sent when the _init() method has completed
