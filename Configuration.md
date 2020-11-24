<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Configuration

**Extends:** [Node](../Node)

## Description

Card Gaming Framework global config and control singleton

## Enumerations

### FocusStyle

```gdscript
const FocusStyle: Dictionary = {"BOTH":2,"SCALED":0,"VIEWPORT":1}
```

The focus style used by the engine
* SCALED means that the cards simply scale up when moused over in the hand
* VIEWPORT means that a larger version of the card appears when mousing over it
* BOTH means SCALED + VIEWPORT

### tokens\_map

```gdscript
const tokens_map: Dictionary = {"bio":"green.svg","blood":"red.svg","gold":"yellow.svg","industry":"grey.svg","magic":"purple.svg","plasma":"blue.svg","tech":"blue.svg","void":"black.svg"}
```

This dictionary contains your defined tokens for cards

The key is the name of the token as it will appear in your scene and labels

The value is the filename which contains your token image. The full path will
be constructed using the token_assets_path variable

This allows us to reuse a token image for more than 1 token type

### nodes\_map

```gdscript
const nodes_map: Dictionary = {"board":"Board","deck":"Board/Deck","discard":"Board/DiscardPile","hand":"Board/Hand"}
```

The below vars predefine the position in your node structure
to reach the nodes relevant to the cards.

Adapt this according to your node structure. Do not prepent /root in front,
as this is assumed.

Optimally this should be moved to its own reference class and set in the autoloader

## Property Descriptions

### fancy\_movement

```gdscript
var fancy_movement: bool
```

Switch this off to disable fancy movement of cards during draw/discard

### card\_scale\_while\_dragging

```gdscript
var card_scale_while_dragging: Vector2
```

The below scales down cards down while being dragged.

if you don't want this behaviour, change it to Vector2(1,1)

### focus\_style

```gdscript
var focus_style
```

If true, then the game will use the card focusing method
where it scales up the card itself.

It will also mean you cannot focus on card on the table.

### UT

```gdscript
var UT: bool
```

Unit Testing flag

### NMAP

```gdscript
var NMAP: Dictionary
```

-----------------------------------------------------------------------------
END Behaviour Constants #
-----------------------------------------------------------------------------
A dictionary of all our container nodes for easy access

### piles

```gdscript
var piles: Array
```

All our pile nodes

### hands

```gdscript
var hands: Array
```

All our hand nodes

### card\_drag\_ongoing

```gdscript
var card_drag_ongoing: Card
```

The card actively being dragged