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

### NODES\_MAP

```gdscript
const NODES_MAP: Dictionary = {"board":"Board","deck":"Board/Deck","discard":"Board/DiscardPile","hand":"Board/Hand"}
```

The below vars predefine the position in your node structure
to reach the nodes relevant to the cards.

Adapt this according to your node structure. Do not prepent /root in front,
as this is assumed.

Optimally this should be moved to its own reference class and set in the autoloader

### TOKENS\_MAP

```gdscript
const TOKENS_MAP: Dictionary = {"bio":"green.svg","blood":"red.svg","gold coin":"yellow.svg","industry":"grey.svg","magic":"purple.svg","plasma":"blue.svg","tech":"blue.svg","void":"black.svg"}
```

This dictionary contains your defined tokens for cards

The key is the name of the token as it will appear in your scene and labels

The value is the filename which contains your token image. The full path will
be constructed using the token_assets_path variable

This allows us to reuse a token image for more than 1 token type

## Constants Descriptions

### hand\_names

```gdscript
const hand_names: Array = ["hand"]
```

### pile\_names

```gdscript
const pile_names: Array = ["deck","discard"]
```

### ATTACHMENT\_OFFSET

```gdscript
const ATTACHMENT_OFFSET: float = -0.2
```

The amount of offset towards the bottom of their host card
that attachments are placed.

This is a multiplier of the card size.

Put a negative number here if you want attachments to offset
towards the top of the host.

### PLAY\_AREA\_SCALE

```gdscript
const PLAY_AREA_SCALE: Vector2 = "(0.8, 0.8)"
```

The scale of the card while on the play area

### TARGET\_HOVER\_COLOUR

```gdscript
const TARGET_HOVER_COLOUR: Color = "0,0.52,1.3,1.3"
```

The colour to use when hovering over a card with an targetting arrow
to signify a valid target

We are using the same colour as the TARGET_HOVER_COLOUR since they
they match purpose

You can change the colour to something else if  you want however

### ARRAY\_PROPERTY\_JOIN

```gdscript
const ARRAY_PROPERTY_JOIN: String = " - "
```

This is used when filling in card property labels in Card.setup()
when the property is an array, the label will still display it as a string
but will have to join its elements somehow.

The below const defines what string to put between these elements.

### HOST\_HOVER\_COLOUR

```gdscript
const HOST_HOVER_COLOUR: Color = "1,0.8,0,1"
```

The colour to use when hovering over a card with an attachment to signify
a valid host.

We multiply it a bit to make it as bright as FOCUS_HOVER_COLOUR
for the glow effect.

Reduce the multiplier to reduce glow effect or stop it altogether

### TARGETTING\_ARROW\_COLOUR

```gdscript
const TARGET_HOVER_COLOUR: Color = "0,0.52,1.3,1.3"
```

The colour to use when hovering over a card with an targetting arrow
to signify a valid target

We are using the same colour as the TARGET_HOVER_COLOUR since they
they match purpose

You can change the colour to something else if  you want however

### NEIGHBOUR\_PUSH

```gdscript
const NEIGHBOUR_PUSH: float = 0.75
```

The amount of distance neighboring cards are pushed during card focus

It's based on the card width. Bigger percentage means larger push.

### BOTTOM\_MARGIN\_MULTIPLIER

```gdscript
const BOTTOM_MARGIN_MULTIPLIER: float = 0.5
```

The margin towards the bottom of the viewport on which to draw the cards.

More than 0 and the card will appear hidden under the display area.

Less than 0 and it will float higher than the bottom of the viewport

### FocusStyle

```gdscript
const FocusStyle: Dictionary = {"BOTH":2,"SCALED":0,"VIEWPORT":1}
```

The focus style used by the engine
* SCALED means that the cards simply scale up when moused over in the hand
* VIEWPORT means that a larger version of the card appears when mousing over it
* BOTH means SCALED + VIEWPORT

### FOCUS\_HOVER\_COLOUR

```gdscript
const FOCUS_HOVER_COLOUR: Color = "1,1,1,1"
```

The colour to use when hovering over a card.

Reduce the multiplier to reduce glow effect or stop it altogether

### TOKEN\_ASSETS\_PATH

```gdscript
const TOKEN_ASSETS_PATH: String = "res://assets/tokens/"
```

This specifies the location of your token images.
Tokens are always going to be seeked at this location

### NODES\_MAP

```gdscript
const NODES_MAP: Dictionary = {"board":"Board","deck":"Board/Deck","discard":"Board/DiscardPile","hand":"Board/Hand"}
```

The below vars predefine the position in your node structure
to reach the nodes relevant to the cards.

Adapt this according to your node structure. Do not prepent /root in front,
as this is assumed.

Optimally this should be moved to its own reference class and set in the autoloader

### TOKENS\_MAP

```gdscript
const TOKENS_MAP: Dictionary = {"bio":"green.svg","blood":"red.svg","gold coin":"yellow.svg","industry":"grey.svg","magic":"purple.svg","plasma":"blue.svg","tech":"blue.svg","void":"black.svg"}
```

This dictionary contains your defined tokens for cards

The key is the name of the token as it will appear in your scene and labels

The value is the filename which contains your token image. The full path will
be constructed using the token_assets_path variable

This allows us to reuse a token image for more than 1 token type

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

#### Constants Descriptions

### known\_card\_signals

```gdscript
const known_card_signals: Array = ["card_rotated","card_flipped","card_viewed","card_moved_to_board","card_moved_to_pile","card_moved_to_hand","card_token_modified","card_attached","card_unattached","card_attachments_modified","card_targeted"]
```

The working signals cards might send depending on their status changes

#### Method Descriptions

### connect\_new\_card

```gdscript
func connect_new_card(card)
```

When a new card is instanced, it connects all its known signals
to the SignalPropagator