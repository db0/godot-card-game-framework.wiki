<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptTask

**Extends:** [ScriptObject](../ScriptObject) < [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Property Descriptions

### trigger\_details

```gdscript
var trigger_details: Dictionary
```

Stores the details arg passed the signal to use for filtering

### is\_accepted

```gdscript
var is_accepted: bool
```

Stores the details arg passed the signal to use for filtering
If true if this task has been confirmed to run by the player
Only relevant for optional tasks (see [SP](SP).KEY_IS_OPTIONAL)

### is\_skipped

```gdscript
var is_skipped: bool
```

Stores the details arg passed the signal to use for filtering
If true if this task has been confirmed to run by the player
Only relevant for optional tasks (see [SP](SP).KEY_IS_OPTIONAL)

### is\_cost

```gdscript
var is_cost: bool
```

### is\_else

```gdscript
var is_else: bool
```

### needs\_subject

```gdscript
var needs_subject: bool
```

## Method Descriptions

### \_init

```gdscript
func _init(owner, script: Dictionary, _trigger_object, _trigger_details) -> void
```

prepares the script_definition needed by the task to function.

### prime

```gdscript
func prime(_prev_subjects: Array, run_type: int, sceng_stored_int: int) -> var
```

### check\_confirm

```gdscript
func check_confirm() -> var
```

	print_debug("skipped: " + str(is_skipped) +  " valid: " + str(is_valid))