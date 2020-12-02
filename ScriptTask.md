<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptTask

**Extends:** [Reference](../Reference)

## Description

This contains information about one specific task requested by the card
automation

It also contains methods to return properties of the task and to find
the required objects in the game

## Constants Descriptions

### FILTER\_DEGREES

```gdscript
const FILTER_DEGREES: String = "filter_degrees"
```

Filter used in for checking against TRIGGER_DEGREES

### FILTER\_DESTINATION

```gdscript
const FILTER_DESTINATION: String = "filter_destination"
```

Filter for checking against TRIGGER_DESTINATION

### FILTER\_FACEUP

```gdscript
const FILTER_FACEUP: String = "filter_faceup"
```

Filter for checking against TRIGGER_FACEUP

### FILTER\_PROPERTIES

```gdscript
const FILTER_PROPERTIES: String = "filter_properties_"
```

Filter used for checking against Card.properties

This is open ended in the end, as the check can be run either
against the trigger card, or the subjects card
see _check_properties()

### FILTER\_SOURCE

```gdscript
const FILTER_SOURCE: String = "filter_source"
```

Filter for checking against TRIGGER_SOURCE

### FILTER\_TOKEN\_COUNT

```gdscript
const FILTER_TOKEN_COUNT: String = "filter_token_count"
```

Filter used for checking against TRIGGER_NEW_TOKEN_VALUE

### FILTER\_TOKEN\_DIFFERENCE

```gdscript
const FILTER_TOKEN_DIFFERENCE: String = "filter_token_difference"
```

  Filter compared against
* TRIGGER_V_TOKENS_INCREASED
* TRIGGER_V_TOKENS_DECREASED

### FILTER\_TOKEN\_NAME

```gdscript
const FILTER_TOKEN_NAME: String = "filter_token_name"
```

Filter used for checking against TRIGGER_TOKEN_NAME

### KEY\_BOARD\_POSITION

```gdscript
const KEY_BOARD_POSITION: String = "board_position"
```

Used when a script is using one of the following tasks
* move_card_to_board
* move_card_cont_to_board

If Vector2(-1,-1) is specified, it uses the mouse position
which obviously not good for scripts

### KEY\_CARD\_SCENE

```gdscript
const KEY_CARD_SCENE: String = "card_scene"
```

Used when a script is using the spawn_card task

This is the path to the card template scene to use for this card

### KEY\_COMMON\_TARGET\_REQUEST

```gdscript
const KEY_COMMON_TARGET_REQUEST: String = "common_target_request"
```

Used when targeting is required.
* If set to false, then it will reset the targetting, and any
future scripts which require targetting will have to acquire a new
target
* If set to true (default), following tasks
requiring target, will use the previously selected one.

### KEY\_DEGREES

```gdscript
const KEY_DEGREES: String = "degrees"
```

Used when a script is using the rotate_card task

These are the degress in multiples of 90, that the subjects will be rotated.

### KEY\_DEST\_CONTAINER

```gdscript
const KEY_DEST_CONTAINER: String = "dest_container"
```

Used when a script is using one of the following tasks
* move_card_to_container
* move_card_cont_to_cont
* shuffle_container

Specifies the destination container to manipulate

### KEY\_DEST\_INDEX

```gdscript
const KEY_DEST_INDEX: String = "dest_index"
```

Used when placing a card inside a [CardContainer](CardContainer)
in one of the follwing tasks
* move_card_to_container
* move_card_cont_to_cont

When -1 is defined, it is placed on the last position

### KEY\_IS\_COST

```gdscript
const KEY_IS_COST: String = "is_cost"
```

This key is used to mark a task as being a cost requirement before the
rest of the defined tasks can execute.

If any tasks marked as costs will not be able to fulfil, then the whole
script is not executed.

Currently the following tasks support being set as costs:
* rotate_card
* flip_card
* mod_tokens

### KEY\_SET\_FACEUP

```gdscript
const KEY_SET_FACEUP: String = "set_faceup"
```

Used when a script is using the flip_card task. Values are:
* true: The card will be set face-up
* false: The card will be set face-down

### KEY\_SRC\_CONTAINER

```gdscript
const KEY_SRC_CONTAINER: String = "src_container"
```

Used when a script is using one of the following tasks
* move_card_cont_to_cont
* move_card_cont_to_board

Specifies the source container to pick the card from

### KEY\_SUBJECT

```gdscript
const KEY_SUBJECT: String = "subject"
```

See the `KEY_SUBJECT_V_` consts for the possible values for this key

If key does not exist, we set value to [], assuming there's no subjects
in the task.

### KEY\_SUBJECT\_INDEX

```gdscript
const KEY_SUBJECT_INDEX: String = "subject_index"
```

Used when we're seeking a card inside a [CardContainer](CardContainer)
in one of the following tasks
* move_card_cont_to_board
* move_card_cont_to_cont

Default is to seek card at index 0

### KEY\_SUBJECT\_V\_BOARDSEEK

```gdscript
const KEY_SUBJECT_V_BOARDSEEK: String = "boardseek"
```

* If this is the value of the "subject" key,
then we search all cards on the table
by node order, and return **all** candidates that matches the filter

This allows us to make tasks which will affect more than 1 card at
the same time (e.g. "All Soldiers")

### KEY\_SUBJECT\_V\_INDEX

```gdscript
const KEY_SUBJECT_V_INDEX: String = "index"
```

* If this is the value of the "subject" key,
then we pick the card on the specified
source pile by its index among other cards.

### KEY\_SUBJECT\_V\_SELF

```gdscript
const KEY_SUBJECT_V_SELF: String = "self"
```

* If this is the value of the "subject" key,
then the task effects the owner card

### KEY\_SUBJECT\_V\_TARGET

```gdscript
const KEY_SUBJECT_V_TARGET: String = "target"
```

* If this is the value of the "subject" key,
we initiate targetting from the owner card

### KEY\_SUBJECT\_V\_TUTOR

```gdscript
const KEY_SUBJECT_V_TUTOR: String = "tutor"
```

* If this is the value of the "subject" key,
then we search all cards on the specified
pile by node order, and pick the first candidate that matches the filter

### KEY\_TOKEN\_MODIFICATION

```gdscript
const KEY_TOKEN_MODIFICATION: String = "modification"
```

Used when a script is using the mod_tokens task

It specifies the amount we're setting/modifying
or setting it to the exact one

### KEY\_TOKEN\_NAME

```gdscript
const KEY_TOKEN_NAME: String = "token_name"
```

Used when a script is using the mod_tokens task

It specifies the name of the token we're modifying

### KEY\_TOKEN\_SET\_TO\_MOD

```gdscript
const KEY_TOKEN_SET_TO_MOD: String = "set_to_mod"
```

Used when a script is using the mod_tokens task

It specifies if we're modifying the existing amount
or setting it to the exact one

### KEY\_TRIGGER

```gdscript
const KEY_TRIGGER: String = "trigger"
```

Used when a script is triggered by a signal.

Limits the execution depending on the triggering card. Value options are:
* "self": Triggering card has to be the owner of the script
* "another": Triggering card has to not be the owner of the script
* "any" (default): Will execute regardless of the triggering card.

### TRIGGER\_DEGREES

```gdscript
const TRIGGER_DEGREES: String = "degrees"
```

Filter value sent by the trigger Card `card_rotated` signal.

These are the degress in multiples of 90, that the subjects was rotated.

### TRIGGER\_DESTINATION

```gdscript
const TRIGGER_DESTINATION: String = "destination"
```

Filter value sent by one of the trigger [Card](Card)'s following signals:
* card_moved_to_board
* card_moved_to_pile
* card_moved_to_hand
The value will be the node name the Card moved to

### TRIGGER\_FACEUP

```gdscript
const TRIGGER_FACEUP: String = "is_faceup"
```

Filter value sent by the trigger Card `card_flipped` signal.

This is the facing of trigger.
* true: Trigger turned face-up
* false: Trigger turned face-down

### TRIGGER\_HOST

```gdscript
const TRIGGER_HOST: String = "token_name"
```

Filter value sent by the following signals.
* card_attached
* card_unattached
It contains the host object onto which this card attached
of from which it unattached

### TRIGGER\_NEW\_TOKEN\_VALUE

```gdscript
const TRIGGER_NEW_TOKEN_VALUE: String = "new_token_value"
```

Filter value sent by the trigger Card `card_token_modified` signal.

This is the current value of the token.
If token was removed value will be 0

### TRIGGER\_PREV\_TOKEN\_VALUE

```gdscript
const TRIGGER_PREV_TOKEN_VALUE: String = "previous_token_value"
```

Filter value sent by the trigger Card `card_token_modified` signal.

This is the value the token had before it was modified
If token was removed value will be 0

### TRIGGER\_SOURCE

```gdscript
const TRIGGER_SOURCE: String = "source"
```

Filter value sent by one of the trigger Card's following signals:
* card_moved_to_board
* card_moved_to_pile
* card_moved_to_hand
The value will be the node name the Card left

### TRIGGER\_TOKEN\_NAME

```gdscript
const TRIGGER_TOKEN_NAME: String = "token_name"
```

Filter value sent by the trigger Card `card_token_modified` signal.

This is the value of the token name modified

### TRIGGER\_V\_TOKENS\_DECREASED

```gdscript
const TRIGGER_V_TOKENS_DECREASED: String = "decreased"
```

### TRIGGER\_V\_TOKENS\_INCREASED

```gdscript
const TRIGGER_V_TOKENS_INCREASED: String = "increased"
```

## Property Descriptions

### owner

```gdscript
var owner: Card
```

The card which owns this Task

### trigger

```gdscript
var trigger: Card
```

The card which triggered this Task.

It is typically `"self"` during manual execution,
but is `"another"` card during signal-based execution

### subjects

```gdscript
var subjects: Array
```

The subjects is typically a `Card` object
in the future might be other things

### task\_name

```gdscript
var task_name: String
```

The name of the method to call in the ScriptingEngine
to implement this task

### properties

```gdscript
var properties: Dictionary
```

Storage for all details of the task definition

### signal\_details

```gdscript
var signal_details: Dictionary
```

Stores the details arg passed the signal to use for filtering

### has\_init\_completed

```gdscript
var has_init_completed: bool
```

Used by the ScriptingEngine to know if the task
has finished processing targetting

### is\_valid

```gdscript
var is_valid: bool
```

If true if this task is valid to run.
A task is invalid to run if some filter does not match.

## Method Descriptions

### \_init

```gdscript
func _init(card: Card, trigger_card: Card, details: Dictionary, script: Dictionary) -> var
```

prepares the properties needed by the task to function.

### get

```gdscript
func get(property: String)
```

Returns the specified property of the string.
Also sets appropriate defaults when then property has not beend defined.

### finalize

```gdscript
func finalize()
```

## Signals

- signal completed_init(): Sent when the _init() method has completed
