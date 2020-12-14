<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardContainer

**Extends:** [Area2D](../Area2D)

## Description

The CardContainer is meant to have [Card](Card) objects as children nodes
and arrange their indexing and visibility

## Enumerations

### Placements

```gdscript
const Placements: Dictionary = {"BOTTOM_LEFT":8,"BOTTOM_MIDDLE":7,"BOTTOM_RIGHT":6,"LEFT_MIDDLE":5,"NONE":0,"RIGHT_MIDDLE":4,"TOP_LEFT":3,"TOP_MIDDLE":2,"TOP_RIGHT":1}
```

The various automatic placements possible on a card
None means the container will not be adjusted as the viewport changes
All other options will automatically adjust themselves.

## Property Descriptions

### all\_manipulation\_buttons

```gdscript
var all_manipulation_buttons: Array
```

- **Getter**: `get_all_manipulation_buttons`

Cache control button

### placement

```gdscript
export var placement = 0
```

This variable spefifies the position of the card on the game layout
This position will be retained as the window is resized.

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

### highlight

```gdscript
var highlight: Node
```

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

### get\_last\_card

```gdscript
func get_last_card() -> Card
```

Return the card with the lowest index

### get\_first\_card

```gdscript
func get_first_card() -> Card
```

Teturn the card with the highest index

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

### re\_place

```gdscript
func re_place()
```

Adjusts the placement of the node, according to the placement var
So that it always stays in the same approximate location