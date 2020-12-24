<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# SP

**Extends:** [Reference](../Reference)

## Description

SP stands for "ScriptProperties".

This class provides a library for constants which are used a key values
in the Card Script Definition

It also provides a few static functions for comparing filters

## Constants Descriptions

### FILTER\_DEGREES

```gdscript
const FILTER_DEGREES: String = "filter_degrees"
```

Value Type: int.

Filter used in for checking against [TRIGGER_DEGREES](#KEY_MODIFICATION)

### FILTER\_DESTINATION

```gdscript
const FILTER_DESTINATION: String = "filter_destination"
```

Value Type: Dynamic.
* [BoardTemplate](BoardTemplate)
* [CardContainer](CardContainer)(CardContainer)

Filter for checking against [TRIGGER_DESTINATION](#TRIGGER_DESTINATION)

### FILTER\_FACEUP

```gdscript
const FILTER_FACEUP: String = "filter_faceup"
```

Value Type: bool.

Filter for checking against [TRIGGER_FACEUP](#TRIGGER_FACEUP)

### FILTER\_MODIFIED\_PROPERTIES

```gdscript
const FILTER_MODIFIED_PROPERTIES: String = "filter_modified_properties"
```

Value Type: Dictionary.

Filter key used for checking against card_properties_modified details.

Checking for modified properties is a bit trickier than other filters
A signal emited from modified properties, will include as values the
property name changed, and its new and old values.

The filter specified in the card script definition, will have
as the requested property filter, a dictionary inside the card_scripts
with the key [FILTER_MODIFIED_PROPERTIES](#FILTER_MODIFIED_PROPERTIES).

Inside that dictionary will be another dictionary with one key per
property. That key inside will (optionally) have yet another dictionary
within, with specific values to filter. A sample filter script for triggering
only if a specific property was modified would look like this:
```
{"card_properties_modified": {
	"hand": [{
		"name": "flip_card",
		"subject": "self",
		"set_faceup": false
	}],
	"filter_modified_properties":
		{
			"Type": {}
		},
	"trigger": "another"}
}
```
The above example will trigger only if the "Type" property of another card
is modified. But it does not care to what value the Type property changed.

A more advanced trigger might look like this:
```
{"card_properties_modified": {
	"hand": [{
		"name": "flip_card",
		"subject": "self",
		"set_faceup": false
		}],
	"filter_modified_properties": {
		"Type": {
			"new_value": "Orange",
			"previous_value": "Green"
		}
	},
	"trigger": "another"}
}
```
The above example will only trigger on the "Type" property changing on
another card, and only if it changed from "Green" to "Orange"

### FILTER\_MODIFIED\_PROPERTY\_NEW\_VALUE

```gdscript
const FILTER_MODIFIED_PROPERTY_NEW_VALUE: String = "new_value"
```

Value Type: String.

Filter used for checking against [TRIGGER_NEW_PROPERTY_VALUE](#TRIGGER_NEW_PROPERTY_VALUE)

### FILTER\_MODIFIED\_PROPERTY\_PREV\_VALUE

```gdscript
const FILTER_MODIFIED_PROPERTY_PREV_VALUE: String = "previous_value"
```

Value Type: String.

Filter used for checking against [TRIGGER_PREV_PROPERTY_VALUE](#TRIGGER_PREV_PROPERTY_VALUE)

### FILTER\_PROPERTIES

```gdscript
const FILTER_PROPERTIES: String = "filter_properties_"
```

### FILTER\_SOURCE

```gdscript
const FILTER_SOURCE: String = "filter_source"
```

Value Type: Dynamic.
* [BoardTemplate](BoardTemplate)
* [CardContainer](CardContainer)(CardContainer)

Filter for checking against [TRIGGER_SOURCE](#TRIGGER_SOURCE)

### FILTER\_TOKEN\_COUNT

```gdscript
const FILTER_TOKEN_COUNT: String = "filter_token_count"
```

Value Type: int.

Filter used for checking against [TRIGGER_NEW_TOKEN_VALUE](#TRIGGER_NEW_TOKEN_VALUE)

### FILTER\_TOKEN\_DIFFERENCE

```gdscript
const FILTER_TOKEN_DIFFERENCE: String = "filter_token_difference"
```

Value Type: String
* [TRIGGER_V_TOKENS_INCREASED](#TRIGGER_V_TOKENS_INCREASED)
* [TRIGGER_V_TOKENS_DECREASED](#TRIGGER_V_TOKENS_DECREASED)

### FILTER\_TOKEN\_NAME

```gdscript
const FILTER_TOKEN_NAME: String = "filter_token_name"
```

Value Type: String.

Filter used for checking against [TRIGGER_TOKEN_NAME](#TRIGGER_TOKEN_NAME)

### KEY\_ASK\_INTEGER\_MAX

```gdscript
const KEY_ASK_INTEGER_MAX: String = "ask_int_max"
```

Value Type: int

Used by the [ask_integer](ScriptingEngine#ask_integer) task.
Specifies the maximum value the number needs to have

### KEY\_ASK\_INTEGER\_MIN

```gdscript
const KEY_ASK_INTEGER_MIN: String = "ask_int_min"
```

Value Type: int

Used by the [ask_integer](ScriptingEngine#ask_integer) task.
Specifies the minimum value the number needs to have

### KEY\_BOARD\_POSITION

```gdscript
const KEY_BOARD_POSITION: String = "board_position"
```

Value Type: Vector2.

Used in the following tasks
* [move_card_to_board](ScriptingEngine#move_card_to_board)
* [spawn_card](ScriptingEngine#spawn_card)
* [add_grid](ScriptingEngine#add_grid)

It specfies the position of the board to place the subject or object of the task.
If used in combination with [KEY_SUBJECT_COUNT](#KEY_SUBJECT_COUNT)
the task will attempt to place all subjects/objects in a way that they
do not overlap.

### KEY\_DEGREES

```gdscript
const KEY_DEGREES: String = "degrees"
```

Value Type: int.

Used when a script is using the [rotate_card](ScriptingEngine#rotate_card) task.

These are the degress in multiples of 90, that the subjects will be rotated.

### KEY\_DEST\_CONTAINER

```gdscript
const KEY_DEST_CONTAINER: String = "dest_container"
```

Value Type: [Pile](Pile)(Pile).

Used when a script is using one of the following tasks
* [move_card_to_container](ScriptingEngine#move_card_to_container)
* [shuffle_container](ScriptingEngine#shuffle_container)

Specifies the destination container to manipulate

### KEY\_DEST\_INDEX

```gdscript
const KEY_DEST_INDEX: String = "dest_index"
```

Value Type: Dynamic (Default = [KEY_SUBJECT_INDEX_V_BOTTOM](#KEY_SUBJECT_INDEX_V_BOTTOM))
* int
* [KEY_SUBJECT_INDEX_V_TOP](#KEY_SUBJECT_INDEX_V_TOP)
* [KEY_SUBJECT_INDEX_V_BOTTOM](#KEY_SUBJECT_INDEX_V_BOTTOM)

Used when placing a card inside a [CardContainer](CardContainer)
using the [move_card_to_container](ScriptingEngine#move_card_to_container) task
to specify which index inside the CardContainer to place the card

### KEY\_GRID\_NAME

```gdscript
const KEY_GRID_NAME: String = "grid_name"
```

Value Type: String.

Used in the following tasks
* [move_card_to_board](ScriptingEngine#move_card_to_board)
* [spawn_card](ScriptingEngine#spawn_card)
* [add_grid](ScriptingEngine#add_grid)

For `move_card_to_board` and `spawn_card`, if specified,
it will take priority over [KEY_BOARD_POSITION](#KEY_BOARD_POSITION)
The card will be placed to the specified grid on the board

For `add_grid`, if not specified, the grid will be keep the names
defined in the scene. If specified, the node name and label
will use the provided value

This task will not check that the grid exists or that the card's
mandatory grid name matches the grid name. The game has to be developed
to not cause this situation.

### KEY\_IS\_COST

```gdscript
const KEY_IS_COST: String = "is_cost"
```

Value Type: bool.

This key is used to mark a task as being a cost requirement before the
rest of the defined tasks can execute.

If any tasks marked as costs will not be able to fulfil, then the whole
script is not executed.

Currently the following tasks support being set as costs:
* [rotate_card](ScriptingEngine#rotate_card)
* [flip_card](ScriptingEngine#flip_card)
* [mod_tokens](ScriptingEngine#mod_tokens)
* [move_card_to_container](ScriptingEngine#move_card_to_container)
* [move_card_to_board](ScriptingEngine#move_card_to_board)

### KEY\_IS\_OPTIONAL

```gdscript
const KEY_IS_OPTIONAL: String = "is_optional_"
```

Value Type: bool (Default = false)

Specifies whether this script or task can be skipped by the owner.

This value needs to be prepended and placed
depending on what it is making optional

If it is making a sigle task optional, you need to add "task" at the end
and place it inside a task definition
Example:
```
"manual": {
	"board": [
		{"name": "rotate_card",
		"is_optional_task": true,
		"subject": "self",
		"degrees": 90},
	]}
```
If you want to make a whole script optional, then you need to place it on
the same level as the state and append the state name
Example:
```
"card_flipped": {
	"is_optional_board": true,
	"board": [
		{"name": "rotate_card",
		"is_cost": true,
		"subject": "self",
		"degrees": 90}
	]}
```
When set to true, a confirmation window will appear to the player
when this script/task is about to execute.

At the task level, it will ask the player before activating that task only
If that task is a cost, it will also prevent subsequent tasks from firing

At the script level, the whole script if cancelled.

### KEY\_MODIFICATION

```gdscript
const KEY_MODIFICATION: String = "modification"
```

Value Type: Dynamic
* int.
* [VALUE_RETRIEVE_INTEGER](#VALUE_RETRIEVE_INTEGER)

Used when a script is using one of the following tasks:
* [mod_tokens](ScriptingEngine#mod_tokens)

It specifies the amount we're setting/modifying
or setting it to the exact one

### KEY\_MODIFY\_PROPERTIES

```gdscript
const KEY_MODIFY_PROPERTIES: String = "set_properties"
```

Value Type: bool.

Used when a script is using the modify_properties task.
The value is supposed to be a dictionary of `"property name": value` entries

### KEY\_OBJECT\_COUNT

```gdscript
const KEY_OBJECT_COUNT: String = "object_count"
```

Value Type: Dynamic (Default = 1).
* int.
* [VALUE_RETRIEVE_INTEGER](#VALUE_RETRIEVE_INTEGER)

Used in conjunction with the following tasks
* [spawn_card](ScriptingEngine#spawn_card)
* [add_grid](ScriptingEngine#add_grid)

specified how many of the "thing" done by the task, to perform.

### KEY\_SCENE\_PATH

```gdscript
const KEY_SCENE_PATH: String = "scene_path"
```

Value Type: String

Used when a script is using the [spawn_card](ScriptingEngine#spawn_card) task.

This is the path to the card template scene to use for this card

### KEY\_SET\_FACEUP

```gdscript
const KEY_SET_FACEUP: String = "set_faceup"
```

Value Type: bool.
* true: The card will be set face-up
* false: The card will be set face-down

Used when a script is using the [flip_card](ScriptingEngine#flip_card) task.

### KEY\_SET\_TO\_MOD

```gdscript
const KEY_SET_TO_MOD: String = "set_to_mod"
```

Value Type: bool (Default = false).

Used when a script is using one of the following tasks:
* [mod_tokens](ScriptingEngine#mod_tokens)

It specifies if we're modifying the existing amount
or setting it to the exact one

### KEY\_SRC\_CONTAINER

```gdscript
const KEY_SRC_CONTAINER: String = "src_container"
```

Value Type: [Pile](Pile)(Pile).

Used when a script is using one of the following tasks
* [move_card_to_board](ScriptingEngine#move_card_to_board)
* [move_card_to_container](ScriptingEngine#move_card_to_container)
When the following [KEY_SUBJECT](#KEY_SUBJECT) values are also used:
* [KEY_SUBJECT_V_TUTOR](#KEY_SUBJECT_V_TUTOR)
* [KEY_SUBJECT_V_INDEX](#KEY_SUBJECT_V_INDEX)

Specifies the source container to pick the card from

### KEY\_SUBJECT

```gdscript
const KEY_SUBJECT: String = "subject"
```

Value Type: String
* [KEY_SUBJECT_V_TARGET](#KEY_SUBJECT_V_TARGET)
* [KEY_SUBJECT_V_SELF](#KEY_SUBJECT_V_SELF)
* [KEY_SUBJECT_V_BOARDSEEK](#KEY_SUBJECT_V_BOARDSEEK)
* [KEY_SUBJECT_V_TUTOR](#KEY_SUBJECT_V_TUTOR)
* [KEY_SUBJECT_V_PREVIOUS](#KEY_SUBJECT_V_PREVIOUS)

Determines which card, if any, this script will try to affect.

If key does not exist, we set value to [], assuming there's no subjects
in the task.

### KEY\_SUBJECT\_COUNT

```gdscript
const KEY_SUBJECT_COUNT: String = "subject_count"
```

Used when we're seeking a card
to limit the amount to retrieve to this amount
Work with the following tasks and [KEY_SUBJECT](#KEY_SUBJECT) values:
* [move_card_to_container](ScriptingEngine#move_card_to_container)
and [move_card_to_board](ScriptingEngine#move_card_to_board).
	* [KEY_SUBJECT_V_BOARDSEEK](#KEY_SUBJECT_V_BOARDSEEK)
	* [KEY_SUBJECT_V_TUTOR](#KEY_SUBJECT_V_TUTOR)
	* [KEY_SUBJECT_V_INDEX](#KEY_SUBJECT_V_INDEX)
Default is to seek only 1 card.
when used in combination with [KEY_SUBJECT_V_BOARDSEEK](#KEY_SUBJECT_V_BOARDSEEK)
value can also be [KEY_SUBJECT_COUNT_V_ALL](#KEY_SUBJECT_COUNT_V_ALL)
which will simply set all cards that match the filters as subjects

### KEY\_SUBJECT\_COUNT\_V\_ALL

```gdscript
const KEY_SUBJECT_COUNT_V_ALL: String = "all"
```

Value Type:
* int
* [VALUE_RETRIEVE_INTEGER](#VALUE_RETRIEVE_INTEGER)

When specified as the value of [KEY_SUBJECT_COUNT](#KEY_SUBJECT_COUNT),
will retrieve as many cards as match the criteria.
Useful with the following KEY/VALUE combinations
* [move_card_to_container](ScriptingEngine#move_card_to_container)
and [move_card_to_board](ScriptingEngine#move_card_to_board).
	* [KEY_SUBJECT_V_BOARDSEEK](#KEY_SUBJECT_V_BOARDSEEK)
	* [KEY_SUBJECT_V_TUTOR](#KEY_SUBJECT_V_TUTOR)

### KEY\_SUBJECT\_INDEX

```gdscript
const KEY_SUBJECT_INDEX: String = "subject_index"
```

Value Options (Default = 0):
* int
* [KEY_SUBJECT_INDEX_V_TOP](#KEY_SUBJECT_INDEX_V_TOP)
* [KEY_SUBJECT_INDEX_V_BOTTOM](#KEY_SUBJECT_INDEX_V_BOTTOM)

Used when we're seeking a card inside a [CardContainer](CardContainer)
in one of the following tasks
* [move_card_to_board](ScriptingEngine#move_card_to_board)
* [move_card_to_container](ScriptingEngine#move_card_to_container)

Default is to seek card at index 0

### KEY\_SUBJECT\_INDEX\_V\_BOTTOM

```gdscript
const KEY_SUBJECT_INDEX_V_BOTTOM: String = "bottom"
```

Special entry to be used with [KEY_SUBJECT_INDEX](#KEY_SUBJECT_INDEX)
instead of an integer.

If specified, explicitly looks for the "bottom" card of a pile

### KEY\_SUBJECT\_INDEX\_V\_TOP

```gdscript
const KEY_SUBJECT_INDEX_V_TOP: String = "top"
```

Special entry to be used with [KEY_SUBJECT_INDEX](#KEY_SUBJECT_INDEX)
instead of an integer.

If specified, explicitly looks for the top "card" of a pile

### KEY\_SUBJECT\_V\_BOARDSEEK

```gdscript
const KEY_SUBJECT_V_BOARDSEEK: String = "boardseek"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
then we search all cards on the table
by node order, and return candidates equal to KEY_SUBJECT_COUNT
that match the filters

This allows us to make tasks which will affect more than 1 card at
the same time (e.g. "All Soldiers")

### KEY\_SUBJECT\_V\_INDEX

```gdscript
const KEY_SUBJECT_V_INDEX: String = "index"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
then we pick the card on the specified
source pile by its index among other cards.

### KEY\_SUBJECT\_V\_PREVIOUS

```gdscript
const KEY_SUBJECT_V_PREVIOUS: String = "previous"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
then we use the subject specified in the previous task

### KEY\_SUBJECT\_V\_SELF

```gdscript
const KEY_SUBJECT_V_SELF: String = "self"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
then the task affects the owner card only.

### KEY\_SUBJECT\_V\_TARGET

```gdscript
const KEY_SUBJECT_V_TARGET: String = "target"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
we initiate targetting from the owner card

### KEY\_SUBJECT\_V\_TUTOR

```gdscript
const KEY_SUBJECT_V_TUTOR: String = "tutor"
```

* If this is the value of the [KEY_SUBJECT](#KEY_SUBJECT) key,
then we search all cards on the specified
pile by node order, and pick the first candidate that matches the filter

### KEY\_TOKEN\_NAME

```gdscript
const KEY_TOKEN_NAME: String = "token_name"
```

Value Type: String (Default = 1).

Used when a script is using the [mod_tokens](ScriptingEngine#mod_tokens) task.

It specifies the name of the token we're modifying

### KEY\_TRIGGER

```gdscript
const KEY_TRIGGER: String = "trigger"
```

### TRIGGER\_DEGREES

```gdscript
const TRIGGER_DEGREES: String = "degrees"
```

Value Type: int.

Filter value sent by the trigger Card `card_rotated` [signal](Card#signals).

These are the degress in multiples of 90, that the subjects was rotated.

### TRIGGER\_DESTINATION

```gdscript
const TRIGGER_DESTINATION: String = "destination"
```

Value Type: Dynamic.
* [BoardTemplate](BoardTemplate)
* [CardContainer](CardContainer)(CardContainer)

Filter value sent by one of the trigger Card's following [signals](Card#signals):
* card_moved_to_board
* card_moved_to_pile
* card_moved_to_hand
The value will be the node name the Card moved to

### TRIGGER\_FACEUP

```gdscript
const TRIGGER_FACEUP: String = "is_faceup"
```

Value Type: bool.

Filter value sent by the trigger Card `card_flipped` [signal](Card#signals).

This is the facing of trigger.
* true: Trigger turned face-up
* false: Trigger turned face-down

### TRIGGER\_HOST

```gdscript
const TRIGGER_HOST: String = "host"
```

Value Type: Card.

Filter value sent by the following [signals](Card#signals).
* card_attached
* card_unattached
It contains the host object onto which this card attached
or from which it unattached

### TRIGGER\_MODIFIED\_PROPERTY\_NAME

```gdscript
const TRIGGER_MODIFIED_PROPERTY_NAME: String = "property_name"
```

Value Type: String.

Filter value sent by the trigger `card_properties_modified` [signal](Card#signals).

This is the property name

### TRIGGER\_NEW\_PROPERTY\_VALUE

```gdscript
const TRIGGER_NEW_PROPERTY_VALUE: String = "new_property_value"
```

Value Type: String.

Filter value sent by the trigger `card_properties_modified` [signal](Card#signals).

This is the current value of the property.

### TRIGGER\_NEW\_TOKEN\_VALUE

```gdscript
const TRIGGER_NEW_TOKEN_VALUE: String = "new_token_value"
```

Value Type: int.

Filter value sent by the trigger Card `card_token_modified` [signal](Card#signals).

This is the current value of the token.
If token was removed value will be 0

### TRIGGER\_PREV\_PROPERTY\_VALUE

```gdscript
const TRIGGER_PREV_PROPERTY_VALUE: String = "previous_property_value"
```

Value Type: String.

Filter value sent by the trigger `card_properties_modified` [signal](Card#signals).

This is the value the property had before it was modified

### TRIGGER\_PREV\_TOKEN\_VALUE

```gdscript
const TRIGGER_PREV_TOKEN_VALUE: String = "previous_token_value"
```

Value Type: int.

Filter value sent by the trigger Card `card_token_modified` [signal](Card#signals).

This is the value the token had before it was modified
If token was removed value will be 0

### TRIGGER\_SOURCE

```gdscript
const TRIGGER_SOURCE: String = "source"
```

Value Type: Dynamic.
* [BoardTemplate](BoardTemplate)
* [CardContainer](CardContainer)(CardContainer)

Filter value sent by one of the trigger Card's following [signals](Card#signals):
* card_moved_to_board
* card_moved_to_pile
* card_moved_to_hand
The value will be the node name the Card left

### TRIGGER\_TOKEN\_NAME

```gdscript
const TRIGGER_TOKEN_NAME: String = "token_name"
```

Value Type: String.

Filter value sent by the trigger Card `card_token_modified` [signal](Card#signals).

This is the value of the token name modified

### TRIGGER\_V\_TOKENS\_DECREASED

```gdscript
const TRIGGER_V_TOKENS_DECREASED: String = "decreased"
```

Value is sent by trigger when new token count is lower than old token count.
Compared against [FILTER_TOKEN_DIFFERENCE](#FILTER_TOKEN_DIFFERENCE)

### TRIGGER\_V\_TOKENS\_INCREASED

```gdscript
const TRIGGER_V_TOKENS_INCREASED: String = "increased"
```

Value is sent by trigger when new token count is higher than old token count.
Compared against [FILTER_TOKEN_DIFFERENCE](#FILTER_TOKEN_DIFFERENCE)

### VALUE\_RETRIEVE\_INTEGER

```gdscript
const VALUE_RETRIEVE_INTEGER: String = "retrieve_integer"
```

This is a versatile value that can be inserted into any various keys
when a task needs to use a previously inputed integer provided
with a [ask_integer](ScriptingEngine#ask_integer) task.
When detected ,the task will retrieve the stored number and use it as specified

The following keys support this value
* [KEY_MODIFICATION](#KEY_MODIFICATION)
* [KEY_SUBJECT_COUNT](#KEY_SUBJECT_COUNT) (only for specific tasks, see documentation)
* [KEY_OBJECT_COUNT](#KEY_OBJECT_COUNT) (only for specific tasks, see documentation)

## Method Descriptions

### get\_default <small>(static)</small>

```gdscript
func get_default(property: String)
```

Returns the default value any script definition key should have

### filter\_trigger <small>(static)</small>

```gdscript
func filter_trigger(card_scripts, trigger_card, owner_card, signal_details) -> bool
```

### check\_properties <small>(static)</small>

```gdscript
func check_properties(card, card_scripts, type: String = "trigger") -> bool
```

Checks the provided card properties against filters specified in
the provided card_scripts.

Returns true if all the filters match the card properties.
Otherwise returns false.