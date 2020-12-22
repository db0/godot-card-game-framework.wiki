<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptingEngine

**Extends:** [Reference](../Reference)

## Description

This class contains all the functionality required to perform
full rules enforcement on any card.

The automation is based on [ScriptTask](ScriptTask)s. Each such "task" performs a very specific
manipulation of the board state, based on using existing functions
in the object manipulated.
Therefore each task function provides effectively a text-based API

This class is loaded by each card invidually, and contains a link
back to the card object itself

## Property Descriptions

### costs\_dry\_run

```gdscript
var costs_dry_run: bool
```

This flag will be true if we're attempting to find if the card
has costs that need to be paid, before the effects take place.

### can\_all\_costs\_be\_paid

```gdscript
var can_all_costs_be_paid: bool
```

This is set to true whenever we're doing a cost dry-run
and any task marked "is_cost" will not be able to manipulate the
game state as required, either because the board is already at the
requested state, or because something prevents it.

### all\_tasks\_completed

```gdscript
var all_tasks_completed: bool
```

This is checked by the yield in [Card](Card) execute_scripts()
to know when the cost dry-run has completed, so that it can
check the state of `can_all_costs_be_paid`.

### stored\_integer

```gdscript
var stored_integer: int
```

Stores the inputed integer from the ask_integer task

### wait\_for\_tasks

```gdscript
var wait_for_tasks
```

These task will require input from the player, so the subsequent task execution
needs to wait for their completion

## Method Descriptions

### \_init

```gdscript
func _init(card_owner: Card, scripts_queue: Array, check_costs: bool = false) -> void
```

Sets the owner of this Scripting Engine

### run\_next\_script

```gdscript
func run_next_script(card_owner: Card, scripts_queue: Array, prev_subjects: Array) -> var
```

The main engine starts here.
It receives array with all the scripts to execute,
then turns each array element into a ScriptTask object and
send it to the appropriate tasks.

### rotate\_card

```gdscript
func rotate_card(script: ScriptTask) -> int
```

Task for rotating cards

Supports KEY_IS_COST.

Requires the following keys:
* "degrees": int

### flip\_card

```gdscript
func flip_card(script: ScriptTask) -> int
```

Task for flipping cards

Supports KEY_IS_COST.

Requires the following keys:
* "set_faceup": bool

### move\_card\_to\_container

```gdscript
func move_card_to_container(script: ScriptTask) -> var
```

Task for moving cards to other containers

Requires the following keys:
* "container": CardContainer
* (Optional) "dest_index": int

The index position the card can be placed in, are:
* index ==  -1 means last card in the CardContainer
* index == 0 means the the first card in the CardContainer
* index > 0 means the specific index among other cards.

### move\_card\_to\_board

```gdscript
func move_card_to_board(script: ScriptTask) -> var
```

Task for moving card to the board

Requires the following keys:
* "container": CardContainer

### move\_card\_cont\_to\_cont

```gdscript
func move_card_cont_to_cont(script: ScriptTask) -> var
```

Task for moving card from one container to another

Requires the following keys:
* "card_index": int
* "src_container": CardContainer
* "dest_container": CardContainer
* (Optional) "dest_index": int

The index position the card can be placed in, are:
* index ==  -1 means last card in the CardContainer
* index == 0 means the the first card in the CardContainer
* index > 0 means the specific index among other cards.

### move\_card\_cont\_to\_board

```gdscript
func move_card_cont_to_board(script: ScriptTask) -> var
```

Task for playing a card to the board from a container directly.

Requires the following keys:
* [SP#KEY_SUBJECT]: Can accept one of the following values:
	* [KEY_SUBJECT_V_TUTOR](SP#KEY_SUBJECT_V_TUTOR)
	* [KEY_SUBJECT_V_INDEX](SP#KEY_SUBJECT_V_TUTOR)
* [KEY_SUBJECT_INDEX](SP#KEY_SUBJECT_INDEX): Can accept one of the following values:
	* int: An integer within the size of the container
	* [KEY_SUBJECT_INDEX_V_TOP](SP#KEY_SUBJECT_INDEX_V_TOP)
	* [KEY_SUBJECT_INDEX_V_BOTTOM](SP#KEY_SUBJECT_INDEX_V_BOTTOM)
	* [VALUE_RETRIEVE_INTEGER](SP#VALUE_RETRIEVE_INTEGER)
* [KEY_SRC_CONTAINER](SP#KEY_SRC_CONTAINER): [Pile]
* One of the following keys:
	* [KEY_GRID_NAME](SP#KEY_SUBJECT_V_TUTOR)
	* [KEY_BOARD_POSITION](SP#KEY_SUBJECT_V_TUTOR)

### mod\_tokens

```gdscript
func mod_tokens(script: ScriptTask) -> int
```

Task from modifying tokens on a card

Supports KEY_IS_COST.

Requires the following keys:
* "token_name": String
* "modification": int
* (Optional) "set_to_mod": bool

### spawn\_card

```gdscript
func spawn_card(script: ScriptTask) -> void
```

Task from creating a new card instance on the board

Requires the following keys:
* "card_scene": path to .tscn file
* "board_position": Vector2

### shuffle\_container

```gdscript
func shuffle_container(script: ScriptTask) -> void
```

Task from shuffling a CardContainer

Requires the following keys:
* "container": CardContainer

### attach\_to\_card

```gdscript
func attach_to_card(script: ScriptTask) -> void
```

Task from making the owner card an attachment to another card

### host\_card

```gdscript
func host_card(script: ScriptTask) -> void
```

Task for attaching another card to the owner

### modify\_properties

```gdscript
func modify_properties(script: ScriptTask) -> int
```

Task for modifying a card's properties

### ask\_integer

```gdscript
func ask_integer(script: ScriptTask) -> var
```

Requests the player input an integer, then stores it in a script-global
variable to be used by any subsequent task

## Signals

- signal tasks_completed(): Emitted when all tasks have been run succesfully
