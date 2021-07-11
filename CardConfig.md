<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardConfig

**Extends:** [Reference](../Reference)

## Description

This class defines how the properties of the [Card](Card) definition are to be
used during `setup()`

All the properties defined on the card json will attempt to find a matching
label node inside the cards _card_labels dictionary.
If one was not found, an error will be printed.

The exception is properties starting with _underscore. This are considered
Meta properties and the game will not attempt to display them on the card
front.

## Constants Descriptions

### EXPLANATIONS

```gdscript
const EXPLANATIONS: Dictionary = {"Clarification A":"You can even provide longer clarification on card abilities","Keyword 1":"Keyword 1: You can specify explanations for keywords that might appear in the text","Tag 1":"Tag 1: You can add extra explanations for tags"}
```

### NUMBERS\_HIDDEN\_ON\_0

```gdscript
const NUMBERS_HIDDEN_ON_0: Array = []
```

These are number carrying properties, which we want to hide their label
when they're 0, to allow more space for other labels.

### NUMBER\_WITH\_LABEL

```gdscript
const NUMBER_WITH_LABEL: Array = ["Cost","Power"]
```

The name of these properties will be prepended before their value to their label.

### PROPERTIES\_ARRAYS

```gdscript
const PROPERTIES_ARRAYS: Array = ["Tags"]
```

Properties provided in a list which are converted into a string for the
label text, using the array_join() method

### PROPERTIES\_NUMBERS

```gdscript
const PROPERTIES_NUMBERS: Array = ["Cost","Power"]
```

Properties which are converted into string using a format defined in setup()

### PROPERTIES\_STRINGS

```gdscript
const PROPERTIES_STRINGS: Array = ["Type","Requirements","Abilities"]
```

Properties which are placed as they are in appropriate labels

### SCENE\_PROPERTY

```gdscript
const SCENE_PROPERTY: String = "Type"
```

This property matches the name of the scene file (without the .tcsn file)
which is used as a template For this card.

### TYPES\_TO\_HIDE\_IN\_DECKBUILDER

```gdscript
const TYPES_TO_HIDE_IN_DECKBUILDER: Array = ["Token"]
```

The cards where their [SCENE_PROPERTY](#SCENE_PROPERTY) value is in this list
will not be shown in the deckbuilder.

This is useful to prevent a whole class of cards from being shown in the
deckbuilder, without adding `_hide_in_deckbuilder` to each of them