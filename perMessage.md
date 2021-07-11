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

### found\_things

```gdscript
var found_things: int
```

- **Getter**: `count_found_things`

## Method Descriptions

### \_init

```gdscript
func _init(_per_seek: String, _script_owner, _per_definitions: Dictionary, _trigger_object = null, _subjects: Array) -> void
```

### count\_found\_things

```gdscript
func count_found_things() -> int
```

Returns the amount of things the calling script is trying to count.