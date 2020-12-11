<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Highlight

**Extends:** [Control](../Control)

## Description

Sets and modulates the highlight of a Card of CardContainer scene

## Property Descriptions

### owner\_node

```gdscript
var owner_node
```

Stores a reference to the Card that is hosting this node

## Method Descriptions

### set\_highlight

```gdscript
func set_highlight(requestedFocus: bool, hoverColour) -> void
```

Changes card highlight colour.

### highlight\_potential\_card

```gdscript
func highlight_potential_card(colour: Color, potential_cards: Array) -> void
```

Goes through all the potential cards we're currently hovering onto with a card
or targetting arrow, and highlights the one with the highest index among
their common parent.
It also colours the highlight with the provided colour

### highlight\_potential\_container

```gdscript
func highlight_potential_container(colour: Color, potential_containers: Array) -> void
```

Goes through all the potential cards we're currently hovering onto with a card
or targetting arrow, and highlights the one with the highest index among
their common parent.
It also colours the highlight with the provided colour