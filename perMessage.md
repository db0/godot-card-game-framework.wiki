<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# perMessage

**Extends:** [Reference](../Reference)

## Description

Contains details about the way to seek through the game for the
Requested things to count. This is sent to ScriptPer to initiate it.

## Property Descriptions

### per\_seek

```gdscript
var per_seek: String
```

### script\_owner

```gdscript
var script_owner
```

Card type, but cannot type to avoid cyclic dependency

### per\_definitions

```gdscript
var per_definitions: Dictionary
```

### trigger\_object

```gdscript
var trigger_object
```

### subjects

```gdscript
var subjects: Array
```

This is the subject selected by the task from which this per message
originates

### prev\_subjects

```gdscript
var prev_subjects: Array
```

This is the subject selected by the task from which this per message
originates
These are the prev_subject which were sent to the task
from which this per message originates

### found\_things

```gdscript
var found_things: int
```

- **Getter**: `count_found_things`

This is the subject selected by the task from which this per message
originates
These are the prev_subject which were sent to the task
from which this per message originates

## Method Descriptions

### \_init

```gdscript
func _init(_per_seek: String, _script_owner, _per_definitions: Dictionary, _trigger_object = null, _subjects: Array, _prev_subjects: Array) -> void
```

Why do we send each element isolated, instead of just sending the ScriptTask object
from which we extract them directly, I hear you ask?  Because this class
can also be generated as part of a ScriptObject's subject methods, which does not utilize
a ScriptTask object

### count\_found\_things

```gdscript
func count_found_things() -> int
```

Returns the amount of things the calling script is trying to count.