<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CardFront

**Extends:** [Panel](../Panel)

## Description

This class contains details about layout of the card front and the various
labels which compose it.

It also contains methods to adjust the text of the various labels,
while keeping it inside its rect area.

## Property Descriptions

### card\_labels

```gdscript
var card_labels: Dictionary
```

Maps the location of the card front labels so that they're findable even when
The card front is customized for games of different needs
Each card_front scene should have its own script extending this class
which set the dictionary to map to the necessary nodes

See "res://src/custom/CGFCardFront.gd" for an example.

### text\_expansion\_multiplier

```gdscript
var text_expansion_multiplier: Dictionary
```

This dictionary defines how much more a text field is allowed
to expand their rect in order to fit its text before shrinking its font size.

The defaults of 1 means the text will shrink until it all fits within
the originally defined rect of the label.

This is useful for things like card names, where it's preferable to expand
The title rect, instead of reducing the name's font size too much.

You have to be careful with this field, as allowing too much expansion will
lead to cards with a lot of text, having it overflow their boundaries

This dictionary is set inside the script extending this class
according to the needs of the labels defined within.

### compensation\_label

```gdscript
var compensation_label: String
```

If the card text is about to exceed the card's rect due to too much
expansion of a label using text_expansion_multiplier, then the
label specified in this var, will be shrunk extra to compensate.

This string is set inside the script extending this class
according to the needs of their labels defined within.

### original\_font\_sizes

```gdscript
var original_font_sizes: Dictionary
```

### card\_owner

```gdscript
var card_owner
```

Stores a reference to the Card that is hosting this node

## Method Descriptions

### set\_label\_text

```gdscript
func set_label_text(node: Label, value)
```

Set a label node's text.
As the string becomes longer, the font size becomes smaller