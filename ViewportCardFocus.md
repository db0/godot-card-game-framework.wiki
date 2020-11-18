<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ViewportCardFocus

**Extends:** [Node2D](../Node2D)

## Description

This class is meant to serve as your main scene for your card game
In that case, it will enable the game to use hovering viewports
For displaying card information

## Property Descriptions

### previously\_focused\_cards

```gdscript
var previously_focused_cards: Array
```

This array holds all the previously focused cards.

### current\_focus\_source

```gdscript
var current_focus_source: Card
```

This var hold the currently focused card duplicate.

### dupes\_dict

```gdscript
var dupes_dict: Dictionary
```

This ductionary holds the source origin for each dupe.
We use this during cleanup

## Method Descriptions

### focus\_card

```gdscript
func focus_card(card: Card) -> void
```

Displays the card closeup in the Focus viewport

### unfocus

```gdscript
func unfocus(card: Card) -> void
```

Hides the focus viewport when we're done looking at it