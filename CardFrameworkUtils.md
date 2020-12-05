<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardFrameworkUtils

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

### randi\_range <small>(static)</small>

```gdscript
func randi_range(from: int, to: int) -> int
```

Mapping randi_range function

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

### load\_card\_definitions <small>(static)</small>

```gdscript
func load_card_definitions() -> Dictionary
```

Returns the combined Card definitions of all set files

### find\_card\_script <small>(static)</small>

```gdscript
func find_card_script(card_name, trigger) -> Dictionary
```

Seeks in the script definitions of all sets, and returns the script for
the requested card

### confirm <small>(static)</small>

```gdscript
func confirm(script: Dictionary, card_name: String, task_name: String, type: String = "task") -> var
```

