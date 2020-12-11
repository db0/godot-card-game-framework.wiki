<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardBack

**Extends:** [Panel](../Panel)

## Description

## Property Descriptions

### card\_owner

```gdscript
var card_owner
```

Stores a reference to the Card that is hosting this node

## Method Descriptions

### start\_card\_back\_animation

```gdscript
func start_card_back_animation() -> void
```

Each class which extends this has to overwrite this function
with the one specific to its needs

This is the generic function that will be called when the card back
is visible to the player

### stop\_card\_back\_animation

```gdscript
func stop_card_back_animation() -> void
```

Each class which extends this has to overwrite this function
with the one specific to its needs

This is the generic function that will be called when the card back
stops being visible to the player.