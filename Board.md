<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Board

**Extends:** [Node2D](../Node2D)

## Description

Holds Card objects for the player to manipulate

## Property Descriptions

### UT\_mouse\_position

```gdscript
var UT_mouse_position: Vector2
```

Simulated mouse position for Unit Testing

### UT\_current\_mouse\_position

```gdscript
var UT_current_mouse_position: Vector2
```

Simulated mouse position for Unit Testing

### UT\_target\_mouse\_position

```gdscript
var UT_target_mouse_position: Vector2
```

Simulated mouse position for Unit Testing

### UT\_mouse\_speed

```gdscript
var UT_mouse_speed: int
```

Simulated mouse movement speed for Unit Testing.
The bigger the number, the faster the mouse moves

### UT\_interpolation\_requested

```gdscript
var UT_interpolation_requested: bool
```

Set to true if there's an actual interpolation ongoing

### t

```gdscript
var t
```

Used for interpolating

## Method Descriptions

### UT\_interpolate\_mouse\_move

```gdscript
func UT_interpolate_mouse_move(newpos: Vector2, startpos: Vector2 = "(-1, -1)", mouseSpeed: int = 3) -> void
```

This function is called by unit testing to simulate mouse movement on the board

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