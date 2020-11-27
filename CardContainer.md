<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardContainer

**Extends:** [Area2D](../Area2D)

## Description

The CardContainer is meant to have Card objects as children
and arrange their indexing and visibility

## Property Descriptions

### manipulation\_buttons

```gdscript
var manipulation_buttons: Node
```

ManipulationButtons node

### manipulation\_buttons\_tween

```gdscript
var manipulation_buttons_tween: Node
```

ManipulationButtons tween node

### control

```gdscript
var control: Node
```

Control node

### shuffle\_button

```gdscript
var shuffle_button: Node
```

Shuffle button

### all\_manipulation\_buttons

```gdscript
var all_manipulation_buttons: Array
```

- **Getter**: `get_all_manipulation_buttons`

Cache control button

## Method Descriptions

### hide\_buttons

```gdscript
func hide_buttons() -> void
```

Hides manipulation buttons

### show\_buttons

```gdscript
func show_buttons() -> void
```

Shows manipulation buttons

### get\_all\_manipulation\_buttons

```gdscript
func get_all_manipulation_buttons() -> Array
```

Getter for all_manipulation_buttons

Updates Array with all manipulation_button group nodes,
By using group, different tree structures are allowed

### get\_class

```gdscript
func get_class()
```

Overrides the built-in get_class to return "CardContainer" instead of "Area2D"

### get\_all\_cards

```gdscript
func get_all_cards() -> Array
```

Returns an array with all children nodes which are of Card class

### get\_card\_count

```gdscript
func get_card_count() -> int
```

Returns an int with the amount of children nodes which are of Card class

### get\_card

```gdscript
func get_card(idx: int) -> Card
```

Returns a card object of the card in the specified index among all cards.

### get\_card\_index

```gdscript
func get_card_index(card: Card) -> int
```

Returns an int of the index of the card object requested

### get\_random\_card

```gdscript
func get_random_card() -> Card
```

Returns a random card object among the children nodes

### shuffle\_array

```gdscript
func shuffle_array(array: Array) -> void
```

Random array, Global shuffle is not used because we need to randomize through our own random seed

### shuffle\_cards

```gdscript
func shuffle_cards() -> void
```

Randomly rearranges the order of the Card nodes.

### translate\_card\_index\_to\_node\_index

```gdscript
func translate_card_index_to_node_index(index: int) -> int
```

Translates requested card index to true node index.
By that, we mean the index the Card object it would have among all its
siblings, inlcuding non-Card nodes