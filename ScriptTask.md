<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptTask

**Extends:** [ScriptObject](../ScriptObject) < [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Property Descriptions

### trigger

```gdscript
var trigger: Card
```

The card which triggered this Task.

It is typically `"self"` during manual execution,
but is `"another"` card during signal-based execution

### signal\_details

```gdscript
var signal_details: Dictionary
```

Stores the details arg passed the signal to use for filtering

### is\_accepted

```gdscript
var is_accepted: bool
```

If true if this task has been confirmed to run by the player
Only relevant for optional tasks (see [SP](SP).KEY_IS_OPTIONAL)

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, script: Dictionary, prev_subjects: Array, cost_dry_run: bool, sceng_stored_int) -> var
```

prepares the script_definition needed by the task to function.