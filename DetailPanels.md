<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DetailPanels

**Extends:** [VBoxContainer](../VBoxContainer)

## Description

Allows to add extra info for cards under their focus popups.
Typically used in the deckbuilder or in the viewport focus

After adding this node, adjust the info_panel_scene in its details
and have it point to your custom info scene.

## Property Descriptions

### info\_panel\_scene

```gdscript
var info_panel_scene
```

### existing\_details

```gdscript
var existing_details: Dictionary
```

This dictionary holds all detail scenes added to the list
Each entry is an id for the detail (typically its tag or keyword)
and the values are a pointer to the node.

### visible\_details

```gdscript
var visible_details
```

- **Getter**: `get_visible_details`

This dictionary holds all detail scenes added to the list
Each entry is an id for the detail (typically its tag or keyword)
and the values are a pointer to the node.
Returns how many details are currently visible for this card

## Method Descriptions

### setup

```gdscript
func setup() -> void
```

Sets up the illustration detail, as it should always exist first

### hide\_illustration

```gdscript
func hide_illustration() -> void
```

Hides the illustration detail

### show\_illustration

```gdscript
func show_illustration(text: String) -> void
```

Shows the illustration detail. This is different from the usual
details, as we allow the illustration text to change every time.

### hide\_all\_info

```gdscript
func hide_all_info() -> void
```

Hides all created info. Typically used before showing the specific
ones needed for this card

### add\_info

```gdscript
func add_info(id: String, text: String, info_scene: PackedScene = null, requires_refresh: bool = false) -> void
```

Adds a new info node. It requires an id for that node
(Typically the relevant tag or keyword)

If this ID has already been setup, it will just be made visible
If not, It will instance the scene and set up its text.

### get\_visible\_details

```gdscript
func get_visible_details() -> int
```

Getter for visible_details