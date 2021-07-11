<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# DeckLoader

**Extends:** [MenuButton](../MenuButton)

## Description

Gathers all deck files on disk and creates a popup menu for the player
To select one to load.

## Method Descriptions

### load\_all\_decks <small>(static)</small>

```gdscript
func load_all_decks() -> Array
```

Returns an Array of Dictionaries, where each dictionary is the details
of a deck loaded from disk.

## Signals

- signal deck_loaded(deck): This signal carries the chosen deck contents in a dictionary.
