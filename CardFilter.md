<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardFilter

**Extends:** [Reference](../Reference)

## Description

Class to compare card properties against a specified filter

## Property Descriptions

### property

```gdscript
var property: String
```

The property key for which to look in the provided card properties dict

### filter

```gdscript
var filter
```

The property key for which to look in the provided card properties dict
The value against which to compare the value of the property

### comparison

```gdscript
var comparison: String
```

The property key for which to look in the provided card properties dict
The value against which to compare the value of the property
The kind of comparison to perform

### compare\_int\_as\_str

```gdscript
var compare_int_as_str: bool
```

The property key for which to look in the provided card properties dict
The value against which to compare the value of the property
The kind of comparison to perform
If true, will compare integers as strings.

## Method Descriptions

### \_init

```gdscript
func _init(_property: String, _value, _comparison: String = "eq", _compare_int_as_str: bool = false) -> void
```

### check\_card

```gdscript
func check_card(card_properties: Dictionary) -> bool
```

Takes the properties dictionary