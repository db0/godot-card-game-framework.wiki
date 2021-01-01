<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptPer

**Extends:** [ScriptObject](../ScriptObject) < [Reference](../Reference)

## Description

This class is responsible for looking up the amount of per count
that has been requested in a [ScripTask](#ScriptTask)

## Method Descriptions

### \_init

```gdscript
func _init(owner_card: Card, script: Dictionary, per_seek: String, trigger_card = null) -> var
```

prepares the properties needed by the task to function.

### return\_per\_count

```gdscript
func return_per_count() -> int
```

Goes through the subjects specied for this per calculation
and counts the number of "things" requested