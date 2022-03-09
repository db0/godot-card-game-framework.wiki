<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# SelectionWindow

**Extends:** [AcceptDialog](../AcceptDialog)

## Description

## Property Descriptions

### grid\_card\_object\_scene

```gdscript
export var grid_card_object_scene: PackedScene = "[PackedScene:19400]"
```

### info\_panel\_scene

```gdscript
export var info_panel_scene: PackedScene = "[PackedScene:19410]"
```

### selected\_cards

```gdscript
var selected_cards: Array
```

### selection\_count

```gdscript
var selection_count: int
```

### selection\_type

```gdscript
var selection_type: String
```

### is\_selection\_optional

```gdscript
var is_selection_optional: bool
```

### is\_cancelled

```gdscript
var is_cancelled: bool
```

## Method Descriptions

### initiate\_selection

```gdscript
func initiate_selection(card_array: Array, _selection_count: int = 0, _selection_type: String = "min", _selection_optional: bool = false) -> var
```

Populates the selection window with duplicates of the possible cards
Then displays them in a popup for the player to select them.

### on\_selection\_gui\_input

```gdscript
func on_selection_gui_input(event: InputEvent, dupe_selection: Card, origin_card) -> void
```

The player can select the cards using a simple left-click.