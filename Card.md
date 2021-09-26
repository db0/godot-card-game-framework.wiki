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

## Enumerations

### BoardPlacement

```gdscript
const BoardPlacement: Dictionary = {"ANYWHERE":4,"ANY_GRID":3,"GRID_AUTOPLACEMENT":2,"NONE":0,"SPECIFIC_GRID":1}
```

Specifies where a card is allowed to drop on the board

* NONE:  Cards cannot be manually dropped on the board
* SPECIFIC_GRID: Cards can only be manually dropped in Grids of a specific
name on the board. They will use mandatory_grid_name to specify which grid.
* ANY_GRID: Cards can only be manually dropped in BoardPlacementGrids
* ANYWHERE: Cards can only be manually dropped anywhere on the board

### AttachmentOffset

```gdscript
const AttachmentOffset: Dictionary = {"BOTTOM":6,"BOTTOM_LEFT":5,"BOTTOM_RIGHT":7,"LEFT":4,"RIGHT":3,"TOP":1,"TOP_LEFT":0,"TOP_RIGHT":2}
```

### CardState

```gdscript
const CardState: Dictionary = {"DECKBUILDER_GRID":15,"DRAGGED":5,"DROPPING_TO_BOARD":6,"FOCUSED_IN_HAND":1,"FOCUSED_IN_POPUP":12,"FOCUSED_ON_BOARD":8,"IN_HAND":0,"IN_PILE":9,"IN_POPUP":11,"MOVING_TO_CONTAINER":2,"ON_PLAY_BOARD":7,"PREVIEW":14,"PUSHED_ASIDE":4,"REORGANIZING":3,"VIEWED_IN_PILE":10,"VIEWPORT_FOCUS":13}
```

All the Card's Finite State Machine states

This simply is a way to refer to the values with a human-readable name.

See _process_card_state()

## Property Descriptions

### properties

```gdscript
export var properties: Dictionary = {}
```

The properties dictionary will be filled in by the setup() code
according to the card definintion.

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

### attachment\_offset

```gdscript
export var attachment_offset = 1
```

If true, staggers the attachment so the side is also visible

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

### board\_placement

```gdscript
export var board_placement: int = 4
```

Specifies where on the board the card may be placed

### mandatory\_grid\_name

```gdscript
export var mandatory_grid_name: String = ""
```

### card\_back\_design

```gdscript
export var card_back_design: PackedScene = "[Object:null]"
```

Contains the scene which has the Card Back design to use for this card type
It needs to be scene which uses a CardBack class script.

### card\_front\_design

```gdscript
export var card_front_design: PackedScene = "[Object:null]"
```

### targeting\_arrow\_scene

```gdscript
export var targeting_arrow_scene = "[PackedScene:5535]"
```

We use this variable, so that the scene can be overriden with a custom one

### disable\_dropping\_to\_cardcontainers

```gdscript
export var disable_dropping_to_cardcontainers: bool = false
```

If true, the player will not be able to drop dragged cards back into
CardContainers. The player will only be allowed to drop cards to the board
or back into the container they picked them front
The game logic will have to provide another way to send cards to the various
piles
Be careful with this setting, as it will allow the player to drop cards
on top of the hand or pile areas.

### disable\_dragging\_from\_hand

```gdscript
export var disable_dragging_from_hand: bool = false
```

If true, the player will not be able to drag cards out of the hand manually

### disable\_dragging\_from\_board

```gdscript
export var disable_dragging_from_board: bool = false
```

If true, the player will not be able to drag cards around the board manually

### disable\_dragging\_from\_pile

```gdscript
export var disable_dragging_from_pile: bool = false
```

If true, the player will not be able to drag cards out of piles
(Either directly from top, or from popup window

### hand\_drag\_starts\_targeting

```gdscript
export var hand_drag_starts_targeting: bool = false
```

If true, and the player attempt to drag the card out of hand
	then the card will be check on whether it has scripts
	which are [targeting other cards](SP#KEY_SUBJECT_V_TARGET) and if so
	will initiate them.

Be aware that if the targeting task is not [is_cost](SP#KEY_IS_COST), then
other costs and effects of the card will trigger, even if player
decided not to, or couldn't, target anything.

If not, it will act according to
[disable_dragging_from_hand](../#disable-dragging-from-hand)(#disable_dragging_from_hand)

### canonical\_name

```gdscript
var canonical_name: String
```

- **Setter**: `set_card_name`
- **Getter**: `get_card_name`

This is **the** authorative name for this node

If not set, will be set to the value of the Name label in the front.
if that is also not set, will be set.
to the human-readable value of the "name" node property.

### card\_size

```gdscript
var card_size: Vector2
```

- **Setter**: `set_card_size`

Ensures all nodes fit inside this rect.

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

### is\_faceup

```gdscript
var is_faceup: bool
```

- **Setter**: `set_is_faceup`
- **Getter**: `get_is_faceup`

If true, the card will be displayed faceup. If false, it will be facedown

### potential\_host

```gdscript
var potential_host: Card
```

We use this to track multiple cards
when our card is about to drop onto or target them

### potential\_container

```gdscript
var potential_container
```

We use this to track multiple [CardContainer](CardContainer)s
when our card is about to drop onto them

### temp\_properties\_modifiers

```gdscript
var temp_properties_modifiers: Dictionary
```

This hold modifiers to card properties that will be active temporarily.
This avoids triggering the card_properties_modified signal.

Each key is a ScriptingEngine reference, and each value is a dictionary
With the following keys:
* requesting_object: The object which has requested this temp modifier
* modifer: A dictionary with all the modifications requested by this card
	Each key is a (numerical) property name,
	and value is the temp modifier requested for this property.

This allows multiple modifiers may be active at the same time, even from
nested tasks on the same card during an execute_scripts task.

Typically used during
an [execute_scripts()](ScriptingEngine#execute_scripts] task.

### card\_back

```gdscript
var card_back: CardBack
```

The node which has the design of the card back
And the methods which are used for its potential animation.
This will be loaded in `_init_card_back()`

### card\_front

```gdscript
var card_front: CardFront
```

### original\_layouts

```gdscript
var original_layouts: Dictionary
```

### targeting\_arrow

```gdscript
var targeting_arrow
```

This variable will point to the scene which controls the targeting arrow

### buttons

```gdscript
var buttons
```

The node which hosts all manipulation buttons belonging to this card
as well as methods to hide/show them, and connect them to this card.

### tokens

```gdscript
var tokens: TokenDrawer
```

The node which hosts all tokens belonging to this card
as well as the methods retrieve them and to to hide/show their drawer.

### highlight

```gdscript
var highlight
```

The node which manipulates the highlight borders.

## Method Descriptions

### setup

```gdscript
func setup() -> void
```

This function handles filling up the card's labels according to its
card definition dictionary entry.

### modify\_property

```gdscript
func modify_property(property: String, value, check: bool = false, tags: Array = "Manual") -> int
```

### get\_property

```gdscript
func get_property(property: String)
```

Retrieves the value of a property. This should always be used instead of
properties.get() as it takes into account the temp_properties_modifiers var
and also checks for alterant scripts

### get\_property\_and\_alterants

```gdscript
func get_property_and_alterants(property: String, use_global_temp_mods: bool = false) -> var
```

Discovers the modified value of the specified property based
on temp_properties_modifiers and alterants (if it's a number).

Returns a dictionary with the following keys:
* value: The final value of this property after all modifications
* alteration: The  full dictionary returned by
	CFScriptUtils.get_altered_value() but including details about
	temp_properties_modifiers

### resize\_recursively

```gdscript
func resize_recursively(control_node: Node, requested_scale: float) -> void
```

Adjust all control nodes in this card's hierarchy so that they are
scaled according to the requested scale, and then adjusted in position likewise
This allows the card layout to scale without using the .scale property
Which prevents the font from getting blurry

### set\_card\_size

```gdscript
func set_card_size(value: Vector2, ignore_area = false) -> void
```

Sets the card size and adjusts all nodes depending on it.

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

### set\_is\_faceup

```gdscript
func set_is_faceup(value: bool, instant: bool = false, check: bool = false, tags: Array = "Manual") -> int
```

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

* Returns CFConst.ReturnCode.CHANGED if the card actually changed view status
* Returns CFConst.ReturnCode.OK if the card was already in the correct view status
* Returns CFConst.ReturnCode.FAILED if changing the status is now allowed

### get\_is\_viewed

```gdscript
func get_is_viewed() -> bool
```

Getter for is_faceup

### set\_card\_name

```gdscript
func set_card_name(value: String, set_label: bool = true) -> void
```

Setter for canonical_name
Also changes the card label and the node name

### get\_card\_name

```gdscript
func get_card_name() -> String
```

Getter for canonical_name

### set\_name

```gdscript
func set_name(value: String) -> void
```

Overwrites the built-in set name, so that it also sets canonical_name

It's preferrable to set canonical_name instead.

### set\_card\_rotation

```gdscript
func set_card_rotation(value: int, toggle: bool = false, start_tween: bool = true, check: bool = false, tags: Array = "Manual") -> int
```

### get\_card\_rotation

```gdscript
func get_card_rotation() -> int
```

Getter for card_rotation

### get\_potential\_placement\_slot

```gdscript
func get_potential_placement_slot() -> BoardPlacementSlot
```

Discovers if a grid placement slot is currently highlighted to be used

### move\_to

```gdscript
func move_to(targetHost: Node, index: int = -1, board_position = null, tags: Array = "Manual") -> var
```

Arranges so that the card enters the chosen container.

Will take care of interpolation.

If the target container is the board, the card will either be placed at the
mouse position, or at the 'boardPosition' variable.

If placed in a pile, the index determines the card's position
among other card. If it's -1, card will be placed on the bottom of the pile

### execute\_scripts

```gdscript
func execute_scripts(trigger_card: Card, trigger: String = "manual", trigger_details: Dictionary, only_cost_check: bool = false)
```

### retrieve\_scripts

```gdscript
func retrieve_scripts(trigger: String) -> Dictionary
```

Retrieves the card scripts either from those defined on the card
itself, or from those defined in the script definition files

Returns a dictionary of card scripts for this specific card
based on the current trigger.

### get\_state\_exec

```gdscript
func get_state_exec() -> String
```

Determines which play position (board, pile or hand)
a script should look for to find card scripts
based on the card's state.

Returns either "board", "hand", "pile" or "NONE".

### attach\_to\_host

```gdscript
func attach_to_host(host: Card, is_following_previous_host = false, tags: Array = "Manual") -> void
```

### get\_class

```gdscript
func get_class()
```

Overrides the built-in get_class to
Returns "Card" instead of "Area2D"

### reorganize\_self

```gdscript
func reorganize_self() -> void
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
func set_focus(requestedFocus: bool, colour: Color) -> void
```

Changes card focus (highlighted and put on the focus viewport)

### set\_to\_idle

```gdscript
func set_to_idle() -> void
```

Ensures the card's state is in idle mode.

This is useful when the game is paused, but we don't want
cards to stay focused

### get\_focus

```gdscript
func get_focus() -> bool
```

Tells us the focus-state of a card

Returns true if card is currently in focus, else false

### get\_my\_card\_index

```gdscript
func get_my_card_index() -> int
```

Returns the Card's index position among other card objects

### set\_control\_mouse\_filters

```gdscript
func set_control_mouse_filters(value = true) -> void
```

Changes the hosted Control nodes filters

* When set to false, card cannot receive inputs anymore
   (this is useful when card is in motion or in a pile)
* When set to true, card can receive inputs again

### recalculate\_position

```gdscript
func recalculate_position(index_diff = null) -> Vector2
```

Get card position in hand by index
if use oval shape, the card has a certain offset according to the angle

### animate\_shuffle

```gdscript
func animate_shuffle(anim_speed: float, style: int) -> var
```

Animates a card semi-randomly to make it looks like it's being shuffled
Then it returns it to its original location

### check\_play\_costs

```gdscript
func check_play_costs() -> Color
```

This function can be overriden by any class extending Card, in order to provide
a way of checking if a card can be played before dragging it out of the hand.

This method will be called while the card is being focused by the player
If it returns true, the card will be highlighted as normal and the player
will be able to drag it out of the hand

If it returns false, the card will be highlighted with a red tint, and the
player will not be able to drag it out of the hand.

### common\_pre\_move\_scripts

```gdscript
func common_pre_move_scripts(new_host: Node, old_host: Node, move_tags: Array) -> Node
```

This function can be overriden by any class extending Card, in order to provide
a way of running scripts which might change where a card moves

This method will be called before the card moves anywhere,
but before board_placement is evaluted. This allows a card which has been
setup to not allow moves to the board,
(which would normally send it back to its origin container)
to instead be redirected to a pile.
warning-ignore:unused_argument
warning-ignore:unused_argument

### common\_post\_move\_scripts

```gdscript
func common_post_move_scripts(new_host: Node, old_host: Node, move_tags: Array) -> void
```

This function can be overriden by any class extending Card, in order to provide
a way of running scripts for a whole class of cards, based on where the card moves.

This method will be called after the card moves anywhere, to a different
container, or the same. new_host is where it moved to, and old_host
is where it moved from. They can be the same, such as when a card changes
places on the table.
warning-ignore:unused_argument
warning-ignore:unused_argument
warning-ignore:unused_argument

### common\_pre\_execution\_scripts

```gdscript
func common_pre_execution_scripts(trigger: String) -> void
```

This function can be overriden by any class extending Card, in order to provide
a way of running scripts for a whole class of cards, based on what the trigger was
before all normal scripts have been executed

This is useful for example, for paying the costs of one-use cards before executing them
warning-ignore:unused_argument

### common\_pre\_run

```gdscript
func common_pre_run(sceng) -> void
```

This function can be overriden by any class extending Card, in order to provide
a way of running special functions on an extended scripting engine.

It is called after the scripting engine is initiated, but before it's initiated
the first time

warning-ignore:unused_argument

### common\_post\_execution\_scripts

```gdscript
func common_post_execution_scripts(trigger: String) -> void
```

This function can be overriden by any class extending Card, in order to provide
a way of running scripts for a whole class of cards, based on what the trigger was
after all normal scripts have been executed

This is useful for example, for discarding one-use cards after playing them
warning-ignore:unused_argument

## Signals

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
warning-ignore:unused_signal
- signal card_attached(card, trigger, details): Emited whenever the card attaches to another
- signal card_unattached(card, trigger, details): Emited whenever the card unattaches from another
- signal card_properties_modified(card, trigger, details): Emited whenever the card properties are modified
- signal card_targeted(card, trigger, details): Emited whenever the card is targeted by another card.
This signal is not fired by this card directly, but by the card
doing the targeting.
warning-ignore:unused_signal
