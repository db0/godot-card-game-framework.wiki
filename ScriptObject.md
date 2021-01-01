<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptObject

**Extends:** [Reference](../Reference)

## Description

This is a parent class containing the methods for lookup of subjects
and script properties.

It is typically never instanced directly.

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

This is typically set during the _find_subjects() call

### trigger\_card

```gdscript
var trigger_card: Card
```

The card which triggered this script.

### per\_engine

```gdscript
var per_engine
```

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, script: Dictionary, _trigger_card = null) -> void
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
func count_per(per_seek: String, script_owner: Card, per_definitions: Dictionary, _trigger_card = null) -> int
```

### get\_altered\_value <small>(static)</small>

```gdscript
func get_altered_value(_owner_card: Card, task_name: String, task_properties: Dictionary, value: int) -> var
```

### generate\_trigger\_details <small>(static)</small>

```gdscript
func generate_trigger_details(task_name, task_properties) -> Dictionary
```

Parses a [ScriptTask](ScriptTask)
needs to check if its allowed to modify that task.

## Signals

- signal completed_init(): Sent when the _init() method has completed
warning-ignore:unused_signal
