<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# MousePointer

**Extends:** [Area2D](../Area2D)

## Description

This handles the mouse pointer collision shape 2D interactions
It is used for detecting when a card and its elements is being hovered
As we cannot rely on Control node relevant signals due to Godot bugs
such as:
* https://github.com/godotengine/godot/issues/16854
* https://github.com/godotengine/godot/issues/44138

## Constants Descriptions

### MOUSE\_RADIUS

```gdscript
const MOUSE_RADIUS: int = 2
```

The amount of radius in pixels that the mouse collision area

This const is sometimes looked-up by other nodes to determine
their own properties

## Property Descriptions

### current\_focused\_card

```gdscript
var current_focused_card: Card
```

The card that is currently highlighted as a result of this
mouse cursor hovering over it.

### overlaps

```gdscript
var overlaps: Array
```

The card that is currently highlighted as a result of this
mouse cursor hovering over it.
The amount of cards the cursor is hovering. We're using our own
Array instead of get_overlapping_areas() because those are updated
every tick, which causes glitches when the player moves the mouse too fast.

Instead we populate according to signals,which are more immediate

### is\_disabled

```gdscript
var is_disabled: bool
```

- **Setter**: `set_disabled`

The card that is currently highlighted as a result of this
mouse cursor hovering over it.
The amount of cards the cursor is hovering. We're using our own
Array instead of get_overlapping_areas() because those are updated
every tick, which causes glitches when the player moves the mouse too fast.

Instead we populate according to signals,which are more immediate
When set to false, prevents the player from disable interacting with the game.

## Method Descriptions

### determine\_global\_mouse\_pos

```gdscript
func determine_global_mouse_pos() -> Vector2
```

We're using this helper function, to allow our mouse-position relevant code
to work during integration testing
Returns either the adjusted global mouse position
or a fake mouse position provided by integration testing

### disable

```gdscript
func disable() -> void
```

Disables the mouse from interacting with the board

### enable

```gdscript
func enable() -> void
```

Re-enables the mouse interacting with the board

### forget\_focus

```gdscript
func forget_focus() -> void
```

### set\_disabled

```gdscript
func set_disabled(value) -> void
```

