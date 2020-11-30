<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardFrameworkConfiguration

**Extends:** [Node](../Node)

## Description

Card Gaming Framework global config and control singleton

Add it to your autoloads with the name 'cfc'

## Enumerations

### FocusStyle

```gdscript
const FocusStyle: Dictionary = {"BOTH":2,"SCALED":0,"VIEWPORT":1}
```

The focus style used by the engine
* SCALED means that the cards simply scale up when moused over in the hand
* VIEWPORT means that a larger version of the card appears when mousing over it
* BOTH means SCALED + VIEWPORT

### TOKENS\_MAP

```gdscript
const TOKENS_MAP: Dictionary = {"bio":"green.svg","blood":"red.svg","gold coin":"yellow.svg","industry":"grey.svg","magic":"purple.svg","plasma":"blue.svg","tech":"blue.svg","void":"black.svg"}
```

This dictionary contains your defined tokens for cards

The key is the name of the token as it will appear in your scene and labels

The value is the filename which contains your token image. The full path will
be constructed using the token_assets_path variable

This allows us to reuse a token image for more than 1 token type

### NODES\_MAP

```gdscript
const NODES_MAP: Dictionary = {"board":"Board","deck":"Board/Deck","discard":"Board/DiscardPile","hand":"Board/Hand"}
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

### TOKENS\_ONLY\_ON\_BOARD

```gdscript
var TOKENS_ONLY_ON_BOARD: bool
```

If this is set to false, tokens on cards
will not be removed when they exit the board

### SHOW\_TOKEN\_BUTTONS

```gdscript
var SHOW_TOKEN_BUTTONS
```

If true, each token will have a convenient +/- button when expanded
to allow the player to add a remove more of the same

### game\_rng\_seed

```gdscript
var game_rng_seed: String
```

- **Setter**: `set_seed`

The games initial Random Number Generator seed.
When this stays the same, the game randomness will always play the predictable.

### card\_definitions

```gdscript
var card_definitions: Dictionary
```

### signal\_propagator

```gdscript
var signal_propagator
```

### UT

```gdscript
var UT: bool
```

Unit Testing flag

### NMAP

```gdscript
var NMAP: Dictionary
```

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

### game\_rng

```gdscript
var game_rng: RandomNumberGenerator
```

Game random number generator

## Method Descriptions

### set\_seed

```gdscript
func set_seed(_seed: String) -> void
```

Setter for seed.

### instance\_card

```gdscript
func instance_card(card_name: String) -> Card
```

Instances and returns a Card object, based on its name.

## Sub\-classes

### SignalPropagator

#### Method Descriptions

### connect\_new\_card

```gdscript
func connect_new_card(card)
```

When a new card is instanced, it connects all its known signals
to the SignalPropagator