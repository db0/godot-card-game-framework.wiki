<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# Card

**Extends:** [Area2D](../Area2D)

## Description

A basic card object which includes functionality for handling its own
placement and focus.

This class is meant to be used as the basis for your card scripting
Simply make your card scripts extend this class and you'll have all the
provided scripts available.
If your card node type is not Area2D, make sure you change the extends type.

## Constants Descriptions

### DRAGGED

```gdscript
const DRAGGED: int = 5
```

6

### DROPPING\_INTO\_PILE

```gdscript
const DROPPING_INTO_PILE: int = 9
```

10

### DROPPING\_TO\_BOARD

```gdscript
const DROPPING_TO_BOARD: int = 6
```

7

### FOCUSED\_IN\_HAND

```gdscript
const FOCUSED_IN_HAND: int = 1
```

2

### FOCUSED\_IN\_POPUP

```gdscript
const FOCUSED_IN_POPUP: int = 12
```

13

### FOCUSED\_ON\_BOARD

```gdscript
const FOCUSED_ON_BOARD: int = 8
```

9

### IN\_HAND

```gdscript
const IN_HAND: int = 0
```

1

### IN\_PILE

```gdscript
const IN_PILE: int = 10
```

11

### IN\_POPUP

```gdscript
const IN_POPUP: int = 11
```

12

### MOVING\_TO\_CONTAINER

```gdscript
const MOVING_TO_CONTAINER: int = 2
```

3

### ON\_PLAY\_BOARD

```gdscript
const ON_PLAY_BOARD: int = 7
```

8

### PUSHED\_ASIDE

```gdscript
const PUSHED_ASIDE: int = 4
```

5

### REORGANIZING

```gdscript
const REORGANIZING: int = 3
```

4

### VIEWPORT\_FOCUS

```gdscript
const VIEWPORT_FOCUS: int = 13
```

## Property Descriptions

### scripting\_engine

```gdscript
var scripting_engine
```

### properties

```gdscript
export var properties: Dictionary = {}
```

### scripts

```gdscript
export var scripts: Dictionary = {}
```

We export this variable to the editor to allow us to add scripts to each card
object directly instead of only via code.

If this variable is set, it takes precedence over scripts
found in `CardScriptDefinitions.gd`

See `CardScriptDefinitions.gd` for the proper format of a scripts dictionary

### is\_attachment

```gdscript
export var is_attachment: bool = false
```

- **Setter**: `set_is_attachment`
- **Getter**: `get_is_attachment`

If true, the card can be attached to other cards and will follow
their host around the table. The card will always return to its host
when dragged away

### is\_faceup

```gdscript
export var is_faceup: bool = true
```

- **Setter**: `set_is_faceup`
- **Getter**: `get_is_faceup`

If true, the card will be displayed faceup. If false, it will be facedown

### is\_viewed

```gdscript
export var is_viewed: bool = false
```

- **Setter**: `set_is_viewed`
- **Getter**: `get_is_viewed`

If true, the card front will be displayed when mouse hovers over the card
while it's face-down

### card\_rotation

```gdscript
export var card_rotation: int = 0
```

- **Setter**: `set_card_rotation`
- **Getter**: `get_card_rotation`

Specifies the card rotation in increments of 90 degrees

### card\_name

```gdscript
export var card_name: String = ""
```

- **Setter**: `set_card_name`
- **Getter**: `get_card_name`

This is **the** authorative name for this node

If not set, will be set to the value of the Name label in the front.
if that is also not set, will be set.
to the human-readable value of the "name" node property.

### target\_card

```gdscript
var target_card: Card
```

- **Setter**: `set_targetcard`
- **Getter**: `get_targetcard`

Used to store a card succesfully targeted.
It should be cleared from whichever effect requires a target.
once it is used

### target\_dry\_run\_card

```gdscript
var target_dry_run_card: Card
```

Used to store a card targeted via the cost-dry-run mechanism.
it is reset to null every time the properties check is not valid

### state

```gdscript
var state: int
```

Starting state for each card

### attachments

```gdscript
var attachments: Array
```

If this card is hosting other cards,
this list retains links to their objects in order.

### current\_host\_card

```gdscript
var current_host_card: Card
```

If this card is set as an attachment to another card,
this tracks who its host is.

### tokens

```gdscript
var tokens: Dictionary
```

- **Getter**: `get_all_tokens`

A dictionary holding all the tokens placed on this card.

## Method Descriptions

### setup

```gdscript
func setup(cname: String) -> void
```

This function handles filling up the card's labels according to its
card definition dictionary entry.

### set\_is\_attachment

```gdscript
func set_is_attachment(value: bool) -> void
```

Setter for _is_attachment

### get\_is\_attachment

```gdscript
func get_is_attachment() -> bool
```

Getter for _is_attachment

### set\_targetcard

```gdscript
func set_targetcard(card: Card) -> void
```

Setter for target_card

### get\_targetcard

```gdscript
func get_targetcard() -> Card
```

Getter for target_card

### set\_is\_faceup

```gdscript
func set_is_faceup(value: bool, instant: bool = false, check: bool = false) -> int
```

Setter for is_faceup

Flips the card face-up/face-down

* Returns _ReturnCode.CHANGED if the card actually changed rotation
* Returns _ReturnCode.OK if the card was already in the correct rotation

### get\_is\_faceup

```gdscript
func get_is_faceup() -> bool
```

Getter for is_faceup

### set\_is\_viewed

```gdscript
func set_is_viewed(value: bool) -> int
```

Setter for is_faceup

Flips the card face-up/face-down

* Returns _ReturnCode.CHANGED if the card actually changed view status
* Returns _ReturnCode.OK if the card was already in the correct view status
* Returns _ReturnCode.FAILED if changing the status is now allowed

### get\_is\_viewed

```gdscript
func get_is_viewed() -> bool
```

Getter for is_faceup

### set\_card\_name

```gdscript
func set_card_name(value: String) -> void
```

Setter for card_name
Also changes the card label and the node name

### get\_card\_name

```gdscript
func get_card_name() -> String
```

Getter for card_name

### set\_name

```gdscript
func set_name(value: String) -> void
```

Overwrites the built-in set name, so that it also sets card_name

It's preferrable to set card_name instead.

### set\_card\_rotation

```gdscript
func set_card_rotation(value: int, toggle: bool = false, start_tween: bool = true, check: bool = false) -> int
```

Setter for card_rotation.

Rotates the card the specified number of degrees.

If the caller specifies the degree the card already has,
and they have enabled the toggle flag,
then we just reset the card to 0 degrees.

* Returns _ReturnCode.CHANGED if the card actually changed rotation.
* Returns _ReturnCode.OK if the card was already in the correct rotation.
* Returns _ReturnCode.FAILED if an invalid rotation was specified.

### get\_card\_rotation

```gdscript
func get_card_rotation() -> int
```

Getter for card_rotation

### move\_to

```gdscript
func move_to(targetHost: Node2D, index: int = -1, boardPosition: Vector2 = "(-1, -1)") -> var
```

Arranges so that the card enters the chosen container.

Will take care of interpolation.

If the target container is the board, the card will either be placed at the
mouse position, or at the 'boardPosition' variable.

If placed in a pile, the index determines the card's position
among other card. If it's -1, card will be placed on the bottom of the pile

### execute\_scripts

```gdscript
func execute_scripts(trigger_card: Card, trigger: String = "manual", signal_details: Dictionary)
```

### attach\_to\_host

```gdscript
func attach_to_host(host: Card, is_following_previous_host = false) -> void
```

Handles the card becoming an attachment for a specified host Card object

### get\_class

```gdscript
func get_class()
```

Overrides the built-in get_class to
Returns "Card" instead of "Area2D"

### reorganizeSelf

```gdscript
func reorganizeSelf() -> void
```

Ensures the card is placed in the right position in the hand
In relation to the other cards in the hand

It will also adjust the separation between cards depending on the amount
of cards in-hand

### interruptTweening

```gdscript
func interruptTweening() -> void
```

Stops existing card animations then makes sure they're
properly cleaned-up to allow future animations to play.

### set\_focus

```gdscript
func set_focus(requestedFocus: bool) -> void
```

Changes card focus (highlighted and put on the focus viewport)

### get\_focus

```gdscript
func get_focus() -> bool
```

Tells us the focus-state of a card

Returns true if card is currently in focus, else false

### mod\_token

```gdscript
func mod_token(token_name: String, mod: int = 1, set_to_mod: bool = false, check: bool = false) -> int
```

Adds a token to the card

If the token of that name doesn't exist, it creates it according to the config.

If the amount of existing tokens of that type drops to 0 or lower,
the token node is also removed.

### get\_all\_tokens

```gdscript
func get_all_tokens() -> Dictionary
```

Returns a dictionary of card tokens on this card.

* Key is the name of the token.
* Value is the token scene.

### get\_token

```gdscript
func get_token(token_name: String) -> Token
```

Returns the token node of the provided name or null if not found.

### set\_highlight

```gdscript
func set_highlight(requestedFocus: bool, hoverColour) -> void
```

Changes card highlight colour.

### get\_my\_card\_index

```gdscript
func get_my_card_index() -> int
```

Returns the Card's index position among other card objects

### highlight\_potential\_card

```gdscript
func highlight_potential_card(colour: Color) -> void
```

Goes through all the potential cards we're currently hovering onto with a card
or targetting arrow, and highlights the one with the highest index among
their common parent.
It also colours the highlight with the provided colour

### highlight\_potential\_container

```gdscript
func highlight_potential_container(colour: Color) -> void
```

Goes through all the potential cards we're currently hovering onto with a card
or targetting arrow, and highlights the one with the highest index among
their common parent.
It also colours the highlight with the provided colour

### initiate\_targeting

```gdscript
func initiate_targeting(dry_run: bool = false) -> void
```

Will generate a targeting arrow on the card which will follow the mouse cursor.
The top card hovered over by the mouse cursor will be highlighted
and will become the target when complete_targeting() is called

### complete\_targeting

```gdscript
func complete_targeting() -> void
```

Will end the targeting process.

The top card which is hovered (if any) will become the target and inserted
into the target_card property for future use.

### set\_control\_mouse\_filters

```gdscript
func set_control_mouse_filters(value = true) -> void
```

Changes the hosted Control nodes filters

* When set to false, card cannot receive inputs anymore
   (this is useful when card is in motion or in a pile)
* When set to true, card can receive inputs again

### set\_manipulation\_button\_mouse\_filters

```gdscript
func set_manipulation_button_mouse_filters(value = true) -> void
```

Changes the hosted Manipulation button node mouse filters

* When set to false, buttons cannot receive inputs anymore
   (this is useful when card is in hand or a pile)
* When set to true, buttons can receive inputs again

### recalculate\_position

```gdscript
func recalculate_position(index_diff = null) -> Vector2
```

Get card position in hand by index
if use oval shape, the card has a certain offset according to the angle

### animate\_shuffle

```gdscript
func animate_shuffle(anim_speed: float, style: String = "corgi") -> var
```

Animates a card semi-randomly to make it looks like it's being shuffled
Then it returns it to its original location

## Signals

- signal initiated_targeting(): 
- signal target_selected(card): Emitted whenever the card has selected a target.
- signal card_rotated(card, trigger, details): Emitted whenever the card is rotated
The signal must send its name as well (in the trigger var)
Because it's sent by the SignalPropagator to all cards and they use it
To filter.
- signal card_flipped(card, trigger, details): Emitted whenever the card flips up/down
- signal card_viewed(card, trigger, details): Emitted whenever the card is viewed while face-down
- signal card_moved_to_board(card, trigger, details): Emited whenever the card is moved to the board
- signal card_moved_to_pile(card, trigger, details): Emited whenever the card is moved to a pile
- signal card_moved_to_hand(card, trigger, details): Emited whenever the card is moved to a hand
- signal card_token_modified(card, trigger, details): Emited whenever the card's tokens are modified
- signal card_attached(card, trigger, details): Emited whenever the card attaches to another
- signal card_unattached(card, trigger, details): Emited whenever the card unattaches from another
- signal card_targeted(card, trigger, details): Emited whenever the card is targeted by another card.
This signal is not fired by this card directly, but by the card
doing the targeting.
warning-ignore:unused_signal
