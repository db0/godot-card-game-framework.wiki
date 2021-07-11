<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DBListCardObject

**Extends:** [HBoxContainer](../HBoxContainer)

## Description

An object displaying a card summary in the Deckbuilder available cards area
and providing controls to add it to the deck.

## Property Descriptions

### deck\_card\_object

```gdscript
var deck_card_object: DBDeckCardObject
```

A potential link to the card summary in the deck itself.
If it is null, it will be created as soon as the card is added to the deck

### grid\_card\_object

```gdscript
var grid_card_object: DBGridCardObject
```

### deckbuilder

```gdscript
var deckbuilder
```

A pointer back to the deckbuilder scene

### max\_allowed

```gdscript
var max_allowed: int
```

The max quantity allowed for this particular card

### quantity

```gdscript
var quantity: int
```

- **Setter**: `set_quantity`

The amount of this card selected to be added to the deck.

### card\_properties

```gdscript
var card_properties: Dictionary
```

The properties of the card, used for filtering

### card\_name

```gdscript
var card_name: String
```

The canonical card name of this card

### quantity\_property

```gdscript
export var quantity_property: String = "_max_allowed"
```

We will look for this card property to determine how many possible
copies of the card are allowed in the deck. A value of 0 (or undefined)
Will allow as many copies as the max_quantity

## Method Descriptions

### set\_quantity

```gdscript
func set_quantity(value) -> void
```

Setter for quantity

Will also set the correct button as pressed when the quantity is changed
elsewhere.

### setup

```gdscript
func setup(_card_name: String, count = 0) -> void
```

This is used to prepare the values of this object

### setup\_grid\_card\_object

```gdscript
func setup_grid_card_object() -> void
```

### setup\_max\_quantity

```gdscript
func setup_max_quantity(force: int = 0) -> void
```

Sets the max amount of this card allowe in a deck
This can be adjusted from the card properties, or from the deckbuilder
exported variables.

If less than 6 cards are allowed in the deck, then we provide the users
dedicated buttons, to quickly adjust their values

If 6 or more cards of the same name are allowed in the deck, then we provide
the users with +/- buttons and a freeform integer line editor.

### set\_visibility

```gdscript
func set_visibility(value) -> void
```

