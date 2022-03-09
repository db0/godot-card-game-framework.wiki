<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CVListCardObject

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

An object displaying a card summary in the Card Viewer available cards area.

## Property Descriptions

### grid\_card\_object

```gdscript
var grid_card_object: CVGridCardObject
```

### card\_viewer

```gdscript
var card_viewer
```

A pointer back to the cardlibrary scene

### card\_properties

```gdscript
var card_properties: Dictionary
```

The properties of the card, used for filtering

### card\_name

```gdscript
var card_name: String
```

The properties of the card, used for filtering
The canonical card name of this card

## Method Descriptions

### setup

```gdscript
func setup(_card_name: String) -> void
```

This is used to prepare the values of this object

### setup\_grid\_card\_object

```gdscript
func setup_grid_card_object() -> void
```

### set\_visibility

```gdscript
func set_visibility(value) -> void
```

