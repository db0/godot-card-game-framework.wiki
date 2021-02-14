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

## Method Descriptions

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

### generate\_random\_deck\_name

```gdscript
func generate_random_deck_name() -> String
```

