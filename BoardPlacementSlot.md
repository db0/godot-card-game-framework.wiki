<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# BoardPlacementSlot

**Extends:** [Control](../Control)

## Description

Represents a spot on the placement grid that is used to organize
cards on the board.

## Property Descriptions

### occupying\_card

```gdscript
var occupying_card
```

If a card is placed on this spot, this variable will hold a reference
to the Card object
and no other card can be placed in this slot

### owner\_grid

```gdscript
var owner_grid
```

Stores a reference to the owning BoardPlacementGrid object

## Method Descriptions

### is\_highlighted

```gdscript
func is_highlighted() -> bool
```

Returns true if this slot is highlighted, else false

### set\_highlight

```gdscript
func set_highlight(requested: bool, hoverColour) -> void
```

Changes card highlight colour.

### get\_grid\_name

```gdscript
func get_grid_name() -> String
```

Returns the name of the grid which is hosting this slot.
This is typically used with CFConst.BoardDropPlacement.SPECIFIC_GRID