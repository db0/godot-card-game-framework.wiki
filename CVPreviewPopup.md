<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CVPreviewPopup

**Extends:** [Popup](../Popup)

## Description

The popup with an instance of a card instide.
Typically in larger version for easy viewing.

## Property Descriptions

### preview\_card

```gdscript
var preview_card: Card
```

The card currently being shown in a popup.

### focus\_info

```gdscript
var focus_info: Node
```

The popup panel which contains the card.

## Method Descriptions

### get\_preview\_placement

```gdscript
func get_preview_placement() -> Vector2
```

Figures out where to place the card preview in respect to the player's mouse.

### show\_preview\_card

```gdscript
func show_preview_card(card_name) -> void
```

Instances a card object. Populates it with the card details
Then displays it in the popup.

### hide\_preview\_card

```gdscript
func hide_preview_card() -> void
```

Deinstances the currently shown card.