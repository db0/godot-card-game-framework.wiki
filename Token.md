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

### token\_drawer

```gdscript
var token_drawer
```

### count\_label

```gdscript
var count_label
```

## Method Descriptions

### setup

```gdscript
func setup(token_name: String, _token_drawer = null) -> void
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

### get\_count\_and\_alterants

```gdscript
func get_count_and_alterants() -> var
```

Discovers the modified value of this token
from alterants

Returns a dictionary with the following keys:
* count: The final value of this token after all modifications
* alteration: The full dictionary returned by
	CFScriptUtils.get_altered_value()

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

Returns the lowercase name of the token