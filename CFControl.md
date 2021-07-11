<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CFControl

**Extends:** [Node](../Node)

## Description

Card Gaming Framework Control Singleton

Add it to your autoloads with the name 'cfc'

## Property Descriptions

### ut

```gdscript
var ut: bool
```

Unit Testing flag

### game\_settings

```gdscript
var game_settings: Dictionary
```

This variable stores all custom settings for each game.
It is initiated by looking for [CFConst#SETTINGS_FILENAME], but if it
doesn't exist, defaults to the values specified in CFConst, if applicable.

### game\_paused

```gdscript
var game_paused: bool
```

- **Setter**: `set_game_paused`

If set to true, the player will be prevented from interacting with the game

### are\_all\_nodes\_mapped

```gdscript
var are_all_nodes_mapped: bool
```

If this is false, all CardContainers will pause in their ready() scene
until all other CardContainers have been mapped.

### game\_rng\_seed

```gdscript
var game_rng_seed
```

- **Setter**: `set_seed`

The games initial Random Number Generator seed.
When this stays the same, the game randomness will always play the predictable.

### card\_definitions

```gdscript
var card_definitions: Dictionary
```

This will store all card properties which are placed in the card labels

### set\_scripts

```gdscript
var set_scripts: Dictionary
```

This will store all card scripts

### signal\_propagator

```gdscript
var signal_propagator
```

A class to propagate script triggers to all cards.

### NMAP

```gdscript
var NMAP: Dictionary
```

A dictionary of all our container nodes for easy access

### card\_drag\_ongoing

```gdscript
var card_drag_ongoing: Card
```

The card actively being dragged

### game\_rng

```gdscript
var game_rng: RandomNumberGenerator
```

Game random number generator

### scripting\_engine

```gdscript
var scripting_engine
```

We cannot preload the scripting engine as a const for the same reason
We cannot refer to it via class name.

If we do, it is parsed by the compiler who then considers it
a cyclic reference as the scripting engine refers back to the Card class.

### script\_per

```gdscript
var script_per
```

We cannot preload the per script as a const for the same reason
We cannot refer to it via class name.

If we do, it is parsed by the compiler who then considers it
a cyclic reference as the scripting engine refers back to the Card class.

### alterant\_engine

```gdscript
var alterant_engine
```

We cannot preload the alterant engine as a const for the same reason
We cannot refer to it via class name.

If we do, it is parsed by the compiler who then considers it
a cyclic reference as the scripting engine refers back to the Card class.

### alterant\_cache

```gdscript
var alterant_cache: Dictionary
```

Stores the alterations returned for a specific card-script-value combination.

As the Alterant Engine is scanning all cards in game for alterant scripts
then those scripts can further scan cards in play and trigger other alterants
this can be a quite heavy operations, when there's a few alterants in play.

To avoid this, after each alterant operation, we store the results in this
dictionary, and use them for the next time. This scripts which read properties
or counters to be placed even in _process() while there's alterants in play.

### card\_temp\_property\_modifiers

```gdscript
var card_temp_property_modifiers
```

This is a copy of card.temp_property_modifiers
We store it globally for games which want to have access to it,
before subject cards are selected

This dictionary is not used by default anywhere in the framework.
A game need to explicitly make use of it.

### ov\_utils

```gdscript
var ov_utils
```

## Method Descriptions

### map\_node

```gdscript
func map_node(node) -> void
```

The below code allows us to quickly refer to nodes meant to host cards
(i.e. parents) using an human-readable name.

Since the fully mapped NMAP variable is critical for the good functioning
of the framework, all CardContainers will wait in their ready() process
for NMAP to be completed.

### set\_seed

```gdscript
func set_seed(_seed) -> void
```

Setter for the ranom seed.

### instance\_card

```gdscript
func instance_card(card_name: String) -> Card
```

Instances and returns a Card object, based on its name.

### load\_card\_definitions

```gdscript
func load_card_definitions() -> Dictionary
```

Returns a Dictionary with the combined Card definitions of all set files

### load\_script\_definitions

```gdscript
func load_script_definitions() -> Dictionary
```

Returns a Dictionary with the combined Script definitions of all set files

### set\_game\_paused

```gdscript
func set_game_paused(value: bool) -> void
```

Setter for game_paused

### set\_setting

```gdscript
func set_setting(setting_name: String, value) -> void
```

Whenever a setting is changed via this function, it also stores it
permanently on-disk.

### init\_settings\_from\_file

```gdscript
func init_settings_from_file() -> void
```

Initiates game_settings from the contents of CFConst.SETTINGS_FILENAME

### reset\_game

```gdscript
func reset_game() -> var
```

This function resets the game to the same state as when
the board loads for the first time. Only works when you're running
off of the Main scene.

### flush\_cache

```gdscript
func flush_cache() -> void
```

Empties the alterants cache (only thing cached for now) which will cause
all the alterants engine fire anew for all requests.

This is called after most game-state changes, but there's one notable exception:
if you add an alterant to a card's `scripts` variable manually, then you need
to flush the cache afterwards using this function.

## Signals

- signal all_nodes_mapped(): 
- signal cache_cleared(): 

## Sub\-classes

### SignalPropagator

#### Property Descriptions

### known\_card\_signals

```gdscript
var known_card_signals: Array
```

The working signals cards might send depending on their status changes
this array can be extended by signals added by other games

#### Method Descriptions

### connect\_new\_card

```gdscript
func connect_new_card(card)
```

When a new card is instanced, it connects all its known signals
to the SignalPropagator