<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# AlterantEngine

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

### all\_alterations\_completed

```gdscript
var all_alterations_completed: bool
```

This is checked by the yield in [Card](Card) execute_scripts()
to know when the cost dry-run has completed, so that it can
check the state of `can_all_costs_be_paid`.

### wait\_for\_tasks

```gdscript
var wait_for_tasks
```

These task will require input from the player, so the subsequent task execution
needs to wait for their completion

This variable can be extended when this class is extended with new tasks

### alteration

```gdscript
var alteration: int
```

## Method Descriptions

### \_init

```gdscript
func _init(trigger_card: Card, alterant_card: Card, scripts_queue: Array, task_details: Dictionary) -> void
```

### calculate\_next\_alteration

```gdscript
func calculate_next_alteration(trigger_card: Card, alterant_card: Card, scripts_queue: Array, task_details: Dictionary) -> var
```

### calculate\_alteration

```gdscript
func calculate_alteration(script: ScriptAlter) -> void
```

## Signals

- signal alterationss_completed(): Emitted when all tasks have been run succesfully
