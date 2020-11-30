<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardConfig

**Extends:** [Reference](../Reference)

## Description

This class defines how the properties of the Card definition are to be
used during Card `setup()`

## Constants Descriptions

### SCENE\_PROPERTY

```gdscript
const SCENE_PROPERTY: String = "Type"
```

This property matches the name of the scene which is used as a template
For this card.

### PROPERTIES\_NUMBERS

```gdscript
const PROPERTIES_NUMBERS: Array = ["Cost"]
```

Properties which are converted into string using a format defined in setup()

### PROPERTIES\_ARRAYS

```gdscript
const PROPERTIES_ARRAYS: Array = ["Tags"]
```

Properties provided in a list which are converted into a list for the
label, using the array_join() method

### PROPERTIES\_STRINGS

```gdscript
const PROPERTIES_STRINGS: Array = ["Type","Requirements","Abilities"]
```

Properties which are placed as they are in appropriate labels

### META

```gdscript
const META: Array = ["_template"]
```

Properties which are not visible on the card front, but are nevertheless
needed for the game in some way.