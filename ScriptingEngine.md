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

### custom

```gdscript
var custom: CustomScripts
```

## Method Descriptions

### run\_next\_script

```gdscript
func run_next_script(card_owner: Card, scripts_queue: Array, trigger_card: Card, signal_details: Dictionary) -> var
```

The main engine starts here.
It receives array with all the scripts to execute,
then turns each array element into a ScriptTask object and
send it to the appropriate tasks.

### rotate\_card

```gdscript
func rotate_card(script: ScriptTask) -> void
```

Task for rotating cards

Requires the following keys:
* "degrees": int

### flip\_card

```gdscript
func flip_card(script: ScriptTask) -> void
```

Task for flipping cards

Requires the following keys:
* "set_faceup": bool

### move\_card\_to\_container

```gdscript
func move_card_to_container(script: ScriptTask) -> void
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
func move_card_to_board(script: ScriptTask) -> void
```

Task for moving card to the board

Requires the following keys:
* "container": CardContainer

### move\_card\_cont\_to\_cont

```gdscript
func move_card_cont_to_cont(script: ScriptTask) -> void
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
func move_card_cont_to_board(script: ScriptTask) -> void
```

Task for playing a card to the board from a container directly.

Requires the following keys:
* "card_index": int
* "src_container": CardContainer

### mod\_tokens

```gdscript
func mod_tokens(script: ScriptTask) -> void
```

Task from modifying tokens on a card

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

## Signals

- signal scripts_completed(): Emitted when all scripts have finished running
