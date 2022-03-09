<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Board

**Extends:** [Control](../Control)

## Description

Mean to serve as the main play area for [Card](Card) objects.

It functions almost like a [CardContainer](CardContainer).

## Property Descriptions

### counters

```gdscript
var counters: Counters
```

Simulated mouse position for Unit Testing
Simulated mouse position for Unit Testing
Simulated mouse position for Unit Testing
Simulated mouse movement speed for Unit Testing.
The bigger the number, the faster the mouse moves
Set to true if there's an actual interpolation ongoing
Used for interpolating
Used for finding the counters node and modifying them
This variable has to exist if the [mod_counters](ScriptingEngine#mod_counters)
task is to be used.

### mouse\_pointer

```gdscript
var mouse_pointer: MousePointer
```

## Method Descriptions

### get\_all\_cards

```gdscript
func get_all_cards() -> Array
```

Returns an array with all children nodes which are of Card class

### get\_all\_scriptables

```gdscript
func get_all_scriptables() -> Array
```

Overridable function which returns all objects on the table which can
be used as subjects by the scripting engine.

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

### get\_grid

```gdscript
func get_grid(grid_name: String) -> BoardPlacementGrid
```

Returns the BoardPlacementGrid object with the specified name

### get\_final\_placement\_node

```gdscript
func get_final_placement_node(card: Card) -> Node
```

warning-ignore:unused_argument