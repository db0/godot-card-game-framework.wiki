<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptTask

**Extends:** [ScriptObject](../ScriptObject) < [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Property Descriptions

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

### is\_skipped

```gdscript
var is_skipped: bool
```

## Method Descriptions

### \_init

```gdscript
func _init(owner_card: Card, script: Dictionary, prev_subjects: Array, cost_dry_run: bool, sceng_stored_int, _trigger_card, trigger_details) -> var
```

prepares the script_definition needed by the task to function.