<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardContainer

**Extends:** [Area2D](../Area2D)

## Description

The CardContainer is meant to have [Card](Card) objects as children nodes
and arrange their indexing and visibility

## Enumerations

### Anchors

```gdscript
const Anchors: Dictionary = {"BOTTOM_LEFT":8,"BOTTOM_MIDDLE":7,"BOTTOM_RIGHT":6,"CONTROL":9,"LEFT_MIDDLE":5,"NONE":0,"RIGHT_MIDDLE":4,"TOP_LEFT":3,"TOP_MIDDLE":2,"TOP_RIGHT":1}
```

The various automatic Anchors possible for a CardContainer
NONE means the container will not stay anchored to the screen
and will not adjust its position if the viewport changes.
Use this setting if your game is not expected to use different resolutions
or you want this CardContainer to be placed somewhere other than the
edge of the viewport (although you could adjust that in code as well)

All other options will automatically adjust the position of the
CardContainer if the resolution changes

## Property Descriptions

### placement

```gdscript
export var placement = 0
```

Spefifies the anchor of the card on the screen layout
This placement will be retained as the window is resized.

### overlap\_shift\_direction

```gdscript
export var overlap_shift_direction = 0
```

Spefifies the anchor of the card on the screen layout
This placement will be retained as the window is resized.
In case of multiple CardContainers using the same anchor placement,
specifies whether this container should displace itself to make space
for the others, and how.

### index\_shift\_priority

```gdscript
export var index_shift_priority = 0
```

Spefifies the anchor of the card on the screen layout
This placement will be retained as the window is resized.
In case of multiple CardContainers using the same anchor placement,
specifies whether this container should displace itself to make space
for the others, and how.
In case of multiple CardContainers using the same anchor placement
specifies which container should be displaced more.

### card\_size

```gdscript
export var card_size: Vector2 = "(150, 240)"
```

Spefifies the anchor of the card on the screen layout
This placement will be retained as the window is resized.
In case of multiple CardContainers using the same anchor placement,
specifies whether this container should displace itself to make space
for the others, and how.
In case of multiple CardContainers using the same anchor placement
specifies which container should be displaced more.

### show\_manipulation\_buttons

```gdscript
export var show_manipulation_buttons: bool = true
```

If set to false, no manipulation buttons will appear when hovering
over this container.

### accumulated\_shift

```gdscript
var accumulated_shift: Vector2
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement

### manipulation\_buttons

```gdscript
var manipulation_buttons: Node
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement
ManipulationButtons node

### manipulation\_buttons\_tween

```gdscript
var manipulation_buttons_tween: Node
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement
ManipulationButtons node
ManipulationButtons tween node

### control

```gdscript
var control: Node
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement
ManipulationButtons node
ManipulationButtons tween node
Control node

### shuffle\_button

```gdscript
var shuffle_button: Node
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement
ManipulationButtons node
ManipulationButtons tween node
Control node
Shuffle button

### highlight

```gdscript
var highlight: Node
```

Used for debugging
Stores how much this container has moved from its original anchor placement
as a result of other containers sharing the same anchor placement
ManipulationButtons node
ManipulationButtons tween node
Control node
Shuffle button
Container higlight

## Method Descriptions

### are\_cards\_still\_animating

```gdscript
func are_cards_still_animating() -> bool
```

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

### has\_card

```gdscript
func has_card(card: Card) -> bool
```

Returns true if this card container has a Card object matching the specified one

### has\_card\_name

```gdscript
func has_card_name(card_name: String) -> bool
```

Returns true is any card in this card container has a canonical_name
that matches the provided argument.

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

### get\_final\_placement\_node

```gdscript
func get_final_placement_node(card: Card) -> Node
```

Overridable function to allow the container to specify different
effects to happen when a card is attempted to be added
It should always return a valid node to put the card in

For example, this can be used by a [Hand](Hand) to discard excess cards
warning-ignore:unused_argument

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

## Signals

- signal shuffle_completed(): 
