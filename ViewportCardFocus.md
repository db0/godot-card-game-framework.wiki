<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ViewportCardFocus

**Extends:** [Node2D](../Node2D)

## Description

This class is meant to serve as your main scene for your card game
In that case, it will enable the game to use hovering viewports
For displaying card information

## Property Descriptions

### board\_scene

```gdscript
export var board_scene: PackedScene = "[Object:null]"
```

### info\_panel\_scene

```gdscript
export var info_panel_scene: PackedScene = "[Object:null]"
```

### card\_focus

```gdscript
var card_focus: Node
```

### focus\_info

```gdscript
var focus_info: Node
```

## Method Descriptions

### focus\_card

```gdscript
func focus_card(card: Card, show_preview: bool = true) -> void
```

Displays the card closeup in the Focus viewport

### unfocus

```gdscript
func unfocus(card: Card) -> void
```

Hides the focus viewport when we're done looking at it

### unfocus\_all

```gdscript
func unfocus_all() -> void
```

Tells the currently focused card to stop focusing.