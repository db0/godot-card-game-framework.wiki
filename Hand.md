<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Hand

**Extends:** [CardContainer](../CardContainer) < [Area2D](../Area2D)

## Description

A type of [CardContainer](CardContainer) that stores its Card objects with full visibility
to the player and provides methods for adding new ones and reorganizing them

## Constants Descriptions

### hand\_size

```gdscript
const hand_size: int = 12
```

The maximum amount of cards allowed to draw in this hand

## Property Descriptions

### bottom\_margin

```gdscript
var bottom_margin: float
```

Offsets the hand position based on the configuration

## Method Descriptions

### get\_rightmost\_card

```gdscript
func get_rightmost_card() -> Card
```

A wrapper for the CardContainer's get_last_card()
which make sense for the cards' index in a hand

### get\_leftmost\_card

```gdscript
func get_leftmost_card() -> Card
```

A wrapper for the CardContainer's get_first_card()
which make sense for the cards' index in a hand

### shuffle\_cards

```gdscript
func shuffle_cards() -> void
```

Visibly shuffles all cards in hand

### draw\_card

```gdscript
func draw_card(pile: Pile) -> Card
```

Takes the top card from the specified [CardContainer](CardContainer)
and adds it to this node
Returns a card object drawn

### re\_place

```gdscript
func re_place() -> void
```

Overrides the re_place() function of [CardContainer](CardContainer) in order
to also resize the hand rect, according to how many other
CardContainers exist in the same row/column