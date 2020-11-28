<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardScript

**Extends:** [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Property Descriptions

### owner

```gdscript
var owner: Card
```

The card which owns this CardScript

### trigger

```gdscript
var trigger: Card
```

The card which triggered this CardScript
It is typically self during manual execution
But is another card during signal-based execution

### subject

```gdscript
var subject: Card
```

The subject is typically a Card object
in the future might be other things

### function\_name

```gdscript
var function_name: String
```

The name of the function to call in the ScriptingEngine

### properties

```gdscript
var properties: Dictionary
```

Storage for all details of the script definition

### has\_init\_completed

```gdscript
var has_init_completed: bool
```

Used by the ScriptingEngine to know if the script
has finished processing targetting

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, trigger_card: Card, script: Dictionary) -> var
```

prepares the properties needed by the script to function.

### get

```gdscript
func get(property: String)
```

Returns the specified property of the string.
Also sets appropriate defaults when then property has not beend defined.

## Signals

- signal completed_init(): Sent when the _init() method has completed
