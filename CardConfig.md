<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardConfig

**Extends:** [Reference](../Reference)

## Description

This class defines how the properties of the [Card](Card) definition are to be
used during `setup()`

## Constants Descriptions

### META

```gdscript
const META: Array = ["_template"]
```

Properties which are not visible on the card front, but are nevertheless
needed for the game in some way.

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

### SHRINK\_LABEL

```gdscript
const SHRINK_LABEL: String = "Abilities"
```

If the card text is about to exceed the card's rect due to too much
expansion of a label using TEXT_EXPANSION_MULTIPLIER, then the
below specified label will be shrunk extra to compensate.

### TEXT\_EXPANSION\_MULTIPLIER

```gdscript
const TEXT_EXPANSION_MULTIPLIER: Dictionary = {"Cost":3,"Name":2,"Power":3,"Tags":1.2}
```

This dictionary defines how much more a text field is allowed
to expand their rect in order to fit its text before shrinking it.

The defaults of 1 means the text will shrink until it all fits within
the originally defined rect of the label.

This is useful for things like card names, where it's preferable to expand
The title rect, instead of reducing the name's font size too much.

You have to be careful with this field, as allowing too much expansion will
lead to cards with a lot of text, having it overflow their boundaries