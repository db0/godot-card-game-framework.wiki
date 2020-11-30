<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Token

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

The token class is controlling the creation of new tokens
as well as the control of their counter

## Property Descriptions

### count

```gdscript
export var count: int = 0
```

- **Setter**: `set_count`
- **Getter**: `get_count`

### count\_label

```gdscript
var count_label
```

## Method Descriptions

### setup

```gdscript
func setup(token_name: String) -> void
```

Initializes the token with the right texture and name
based on the values in the configuration

### set\_count

```gdscript
func set_count(value: int = 1) -> void
```

Sets the token counter to the specified value

### get\_count

```gdscript
func get_count() -> int
```

Returns the amount of tokens of this type

### expand

```gdscript
func expand() -> void
```

Reveals the Name label.

Used when the token drawer is expanded

### retract

```gdscript
func retract() -> void
```

Hides the Name label.

Used when the token drawer is withdrawn

### get\_token\_name

```gdscript
func get_token_name() -> String
```

Returns the human-readable name of the token