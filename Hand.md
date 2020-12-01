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