<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# OVUtils

**Extends:** [Reference](../Reference)

## Description

This class is not instanced via its name.
Rather it is instanced using its path from cfc
This allows a game to extend it by extending this class
and then replacing the path in CFConst.PATH_OVERRIDABLE_UTILS
with the location of their extended script.

## Method Descriptions

### populate\_info\_panels

```gdscript
func populate_info_panels(card: Card, focus_info: DetailPanels) -> void
```

Populates the info panels under the card, when it is shown in the
viewport focus or deckbuilder

### get\_subjects

```gdscript
func get_subjects(_subject_request, _stored_integer: int = 0) -> Array
```

