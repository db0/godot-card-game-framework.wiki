<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CFUtils

**Extends:** [Reference](../Reference)

## Description

Card Gaming Framework Utilities

This is a library of static functions.

## Method Descriptions

### shuffle\_array <small>(static)</small>

```gdscript
func shuffle_array(array: Array) -> void
```

Randomize array through our own seed

### randi <small>(static)</small>

```gdscript
func randi() -> int
```

Mapping randi function

### randf <small>(static)</small>

```gdscript
func randf() -> float
```

Mapping randf function

### randi\_range <small>(static)</small>

```gdscript
func randi_range(from: int, to: int) -> int
```

Mapping randi_range function

### randf\_range <small>(static)</small>

```gdscript
func randf_range(from: float, to: float) -> float
```

Mapping randf_range function

### array\_join <small>(static)</small>

```gdscript
func array_join(arr: Array, separator = "") -> String
```

Returns a string of all elements in the array, separared by the
provided separator

### list\_files\_in\_directory <small>(static)</small>

```gdscript
func list_files_in_directory(path: String, prepend_needed: String = "") -> Array
```

Returns a an array of all files in a specific directory.
If a prepend_needed String is passed, only returns files
which start with that string.

### confirm <small>(static)</small>

```gdscript
func confirm(script: Dictionary, card_name: String, task_name: String, type: String = "task") -> var
```

### sort\_index\_ascending <small>(static)</small>

```gdscript
func sort_index_ascending(c1, c2) -> bool
```

Used with sort_custom to find the highest child index among multiple cards

### sort\_card\_containers <small>(static)</small>

```gdscript
func sort_card_containers(c1, c2) -> bool
```

Used with sort_custom to find the highest child index among multiple cards

### sort\_by\_shift\_priority <small>(static)</small>

```gdscript
func sort_by_shift_priority(c1, c2) -> bool
```

Returns an array of CardContainers sorted reverse order of whichever
has to be shifted first to resolve duplicate anchor placement