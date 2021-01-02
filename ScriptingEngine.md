<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# ScriptingEngine

**Extends:** [Reference](../Reference)

## Description

This class contains all the functionality required to perform
full rules enforcement on any card.

The automation is based on [ScriptTask](ScriptTask)s. Each such "task" performs a very specific
manipulation of the board state, based on using existing functions
in the object manipulated. Therefore each task function effectively provides a text-based API.

This class is loaded by each card invidually during execution.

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

This variable can be extended when this class is extended with new tasks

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

Supports [KEY_IS_COST](SP#KEY_IS_COST).

Requires the following keys:
* [KEY_DEGREES](SP#KEY_DEGREES)

### flip\_card

```gdscript
func flip_card(script: ScriptTask) -> int
```

Task for flipping cards

Supports [KEY_IS_COST](SP#KEY_IS_COST).

Requires the following keys:
* [KEY_SET_FACEUP](SP#KEY_SET_FACEUP)

### move\_card\_to\_container

```gdscript
func move_card_to_container(script: ScriptTask) -> var
```

Task for moving card to a [CardContainer](CardContainer)

Supports [KEY_IS_COST](SP#KEY_IS_COST).

* [KEY_DEST_CONTAINER](SP#KEY_DEST_CONTAINER): [CardContainer]
* (Optional) [KEY_DEST_INDEX](SP#KEY_DEST_INDEX): int

### move\_card\_to\_board

```gdscript
func move_card_to_board(script: ScriptTask) -> var
```

Task for playing a card to the board directly.

Supports [KEY_IS_COST](SP#KEY_IS_COST).

Requires one of the following keys
* [KEY_GRID_NAME](SP#KEY_GRID_NAME): String.
	The board grid name to place the card.
* [KEY_BOARD_POSITION](SP#KEY_BOARD_POSITION): Vector2.
	The exact position to place the card.

### mod\_tokens

```gdscript
func mod_tokens(script: ScriptTask) -> int
```

Task from modifying tokens on a card

Supports [KEY_IS_COST](SP#KEY_IS_COST).

Requires the following keys:
* [KEY_TOKEN_NAME](SP#KEY_TOKEN_NAME): String
* [KEY_MODIFICATION](SP#KEY_MODIFICATION): int
* (Optional) [KEY_SET_TO_MOD](SP#KEY_SET_TO_MOD): bool

### spawn\_card

```gdscript
func spawn_card(script: ScriptTask) -> var
```

Task from creating a new card instance on the board

Requires the following keys:
* [KEY_SCENE_PATH](SP#KEY_SCENE_PATH): path to CardTemplate .tscn file
* One of the following:
	* [KEY_GRID_NAME](SP#KEY_GRID_NAME): String.
	The board grid name to place the card.
	* [KEY_BOARD_POSITION](SP#KEY_BOARD_POSITION): Vector2.
	The exact position to place the card.
* (Optional) [KEY_OBJECT_COUNT](SP#KEY_OBJECT_COUNT): int

### shuffle\_container

```gdscript
func shuffle_container(script: ScriptTask) -> void
```

Task from shuffling a CardContainer

Requires the following keys:
* [KEY_DEST_CONTAINER](SP#KEY_DEST_CONTAINER): CardContainer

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

Requires the following values:
* [KEY_MODIFY_PROPERTIES](SP#KEY_MODIFY_PROPERTIES)

### ask\_integer

```gdscript
func ask_integer(script: ScriptTask) -> var
```

Requests the player input an integer, then stores it in a script-global
variable to be used by any subsequent task

### add\_grid

```gdscript
func add_grid(script: ScriptTask) -> var
```

Adds a specified BoardPlacementGrid scene to the board at the specified position

Requires the following keys:
* [KEY_SCENE_PATH](SP#KEY_SCENE_PATH): path to BoardPlacementGrid .tscn file
* (Optional) [KEY_GRID_NAME](SP#KEY_GRID_NAME): String.
* [KEY_BOARD_POSITION](SP#KEY_BOARD_POSITION): Vector2.
* (Optional) [KEY_OBJECT_COUNT](SP#KEY_OBJECT_COUNT): int

### mod\_counter

```gdscript
func mod_counter(script: ScriptTask) -> int
```

Task for modifying a a counter.
If this task is specified, the variable counters **has** to be set
inside the board script

### execute\_scripts

```gdscript
func execute_scripts(script: ScriptTask) -> void
```

Task for executing scripts on subject cards

## Signals

- signal tasks_completed(): Emitted when all tasks have been run succesfully
