<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptAlter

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

If true if this task has been confirmed to run by the player
Only relevant for optional tasks (see [SP](SP).KEY_IS_OPTIONAL)

## Method Descriptions

### \_init

```gdscript
func _init(alteration_script: Dictionary, trigger_card: Card, alterant_card: Card, task_details: Dictionary) -> var
```

