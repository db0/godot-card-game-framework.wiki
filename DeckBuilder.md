<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DeckBuilder

**Extends:** [PanelContainer](../PanelContainer)

## Description

A Deckbuilder which allows players to construct, save and load decks
to use in the game

## Property Descriptions

### deck\_name\_randomizer

```gdscript
export var deck_name_randomizer = "[Object:null]"
```

Contains a link to the random deck name generator reference

### random\_adverb\_miss

```gdscript
export var random_adverb_miss: int = 10
```

Controls how often an random adverb will
not appear in front of the adjective. The higher the number, the less likely
to get an adverb
Adverbs will not appear if adjectives did not.

### random\_adjective\_miss

```gdscript
export var random_adjective_miss: float = 1.1
```

Controls how often an random adjective will
not appear in front of the noun. The higher the number, the less likely
to get an adjective

### random\_append\_miss

```gdscript
export var random_append_miss: int = 2
```

Controls how often an random append will
not appear in front of the deck name.
The higher the number, the less likely to get an append

### second\_noun\_miss

```gdscript
export var second_noun_miss: int = 3
```

Controls how often a second noun will appear in the name.
The higher the number, the less likely a second nount to appear

### max\_quantity

```gdscript
export var max_quantity: int = 3
```

The maximum amount of each card allowed in a deck.
Individual cards can modify  this

### deck\_minimum

```gdscript
export var deck_minimum: int = 52
```

The minimum amount cards required in a deck

### deck\_maximum

```gdscript
export var deck_maximum: int = 60
```

The maximum amount cards required in a deck

### filter\_button\_properties

```gdscript
export var filter_button_properties: Array = ["Type"]
```

Set a property name defined in the cards. The deckbuilder will provide
one button per distinct property of that name
it discovers in your card base. This buttons can be toggled on/off
for quick filtering

Only supports string properties. No tags or integers. Also, all cards
Should have some value in this property. It is suggested this functionality
is only used on properties with few distinct values.

Also, if more than 8 distrinct properties are found, this functionality
will be skipped.

### generation\_keys

```gdscript
export var generation_keys: Array = []
```

If a value in a card property is in this list, the Deckbuilder will call its
value_generation method to attempt to generate the value according to the
game's design.
Make sure that the values specified will never match normal values for that
property.

### info\_panel\_scene

```gdscript
export var info_panel_scene = "[Object:null]"
```

The custom scene which displays the card when its name is hovered.

### deck\_card\_object\_scene

```gdscript
export var deck_card_object_scene = "[PackedScene:18319]"
```

We use this variable, so that the scene can be overriden with a custom one

### list\_card\_object\_scene

```gdscript
export var list_card_object_scene = "[PackedScene:18309]"
```

We use this variable, so that the scene can be overriden with a custom one

### grid\_card\_object\_scene

```gdscript
export var grid_card_object_scene = "[PackedScene:18313]"
```

We use this variable, so that the scene can be overriden with a custom one

### deck\_summary\_scene

```gdscript
export var deck_summary_scene = "[PackedScene:18339]"
```

We use this variable, so that the scene can be overriden with a custom one

### deck\_summaries

```gdscript
var deck_summaries
```

This var will hold a pointer to the deck summaries scene.

## Method Descriptions

### prepate\_filter\_buttons

```gdscript
func prepate_filter_buttons() -> void
```

# Prepares the filter buttons based on the unique values in cards.

### populate\_available\_cards

```gdscript
func populate_available_cards() -> void
```

Populates the list of available cards, with all defined cards in the game

### add\_new\_card

```gdscript
func add_new_card(card_name, category, value) -> DBDeckCardObject
```

Adds a card to the deck.
Ensures that the card is put under its own category for readability

### prepare\_card\_grid

```gdscript
func prepare_card_grid() -> var
```

Slowly loads all cards in to the grid
We use a delay function between each card, to avoid freezing the game
while instancing all the nodes

### generate\_random\_deck\_name

```gdscript
func generate_random_deck_name() -> String
```

Generates a random deck name using on the deck_name_randomizer

### generate\_value

```gdscript
func generate_value(property: String, card_properties: Dictionary)
```

Extend this class and call this function, when your game has a value field
Which is suposed to be autogenerated in some fashion.
warning-ignore:unused_argument
warning-ignore:unused_argument