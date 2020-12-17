<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Pile

**Extends:** [CardContainer](../CardContainer) < [Area2D](../Area2D)

## Description

A type of [CardContainer](CardContainer) objects optional visibility
to the player and provides methods for retrieving and viewing them

## Property Descriptions

### shuffle\_style

```gdscript
export var shuffle_style = 0
```

The shuffle style chosen for this pile. See CFConst.ShuffleStyle documentation.

### faceup\_cards

```gdscript
export var faceup_cards: bool = false
```

If this is set to true, cards on this stack will be placed face-up.
Otherwise they will be placed face-down.

### view\_button

```gdscript
var view_button: Node
```

Popup View button for Piles

### card\_count\_label

```gdscript
var card_count_label: Node
```

## Method Descriptions

### add\_child

```gdscript
func add_child(node, _legible_unique_name = false) -> void
```

Overrides the built-in add_child() method,
To make sure the control node is set to be the last one among siblings.
This way the control node intercepts any inputs.

Also checks if the popup window is currently open, and puts the card
directly there in that case.

### remove\_child

```gdscript
func remove_child(node, _legible_unique_name = false) -> void
```

### reorganize\_stack

```gdscript
func reorganize_stack() -> void
```

Rearranges the position of the contained cards slightly
so that they appear to be stacked on top of each other

### move\_child

```gdscript
func move_child(child_node, to_position) -> void
```

Override the godot builtin move_child() method,
to make sure the $Control node is always drawn on top of Card nodes

### get\_all\_cards

```gdscript
func get_all_cards(scanViewPopup: bool = true) -> Array
```

Overrides [CardContainer](CardContainer) function to include cards in the popup window
Returns an array with all children nodes which are of Card class

### get\_top\_card

```gdscript
func get_top_card() -> Card
```

A wrapper for the CardContainer's get_last_card()
which make sense for the cards' index in a pile

### get\_bottom\_card

```gdscript
func get_bottom_card() -> Card
```

A wrapper for the CardContainer's get_first_card()
which make sense for the cards' index in a pile

### get\_stack\_position

```gdscript
func get_stack_position(card: Card) -> Vector2
```

### shuffle\_cards

```gdscript
func shuffle_cards(animate = true) -> var
```

Randomly rearranges the order of the [Card](Card) nodes.
Pile shuffling includes a fancy animation

### re\_place

```gdscript
func re_place() -> void
```

Overrides the re_place() function of [Pile](Pile) in order
to also restack the cards