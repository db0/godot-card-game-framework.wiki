<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DBDeckCardObject

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

An object displaying a card summary in the Deckbuilder's deck cards area
and providing controls to adjust their quantity..

## Property Descriptions

### quantity

```gdscript
var quantity: int
```

The quantity of a specific card in the deck.
Placed in a label

### card\_name

```gdscript
var card_name: String
```

The quantity of a specific card in the deck.
Placed in a label
The card name which is displayed in the summary

## Method Descriptions

### setup

```gdscript
func setup(_card_name: String, count: int) -> var
```

This is used to prepare the values of this object

### set\_quantity

```gdscript
func set_quantity(value) -> void
```

Updates the Quantity label and variable

## Signals

- signal quantity_changed(value): Sent when the user changes a card quantity directly from the deck area.
