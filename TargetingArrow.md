<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# TargetingArrow

**Extends:** [Line2D](../Line2D)

## Description

Handles drawing a Card's targeting arrow
and specifying the final target

## Property Descriptions

### is\_targeting

```gdscript
var is_targeting: bool
```

If true, the targeting arrow will be drawn towards the mouse cursor

### target\_card

```gdscript
var target_card: Card
```

Used to store a card succesfully targeted.
It should be cleared from whichever effect requires a target.
once it is used

### target\_dry\_run\_card

```gdscript
var target_dry_run_card: Card
```

Used to store a card targeted via the cost-dry-run mechanism.
it is reset to null every time the properties check is not valid

### owner\_card

```gdscript
var owner_card
```

Stores a reference to the Card that is hosting this node

## Method Descriptions

### initiate\_targeting

```gdscript
func initiate_targeting(dry_run: bool = false) -> void
```

Will generate a targeting arrow on the card which will follow the mouse cursor.
The top card hovered over by the mouse cursor will be highlighted
and will become the target when complete_targeting() is called

### complete\_targeting

```gdscript
func complete_targeting() -> void
```

Will end the targeting process.

The top card which is hovered (if any) will become the target and inserted
into the target_card property for future use.

## Signals

- signal initiated_targeting(): Emitted whenever the card spawns a targeting arrow.
- signal target_selected(card): Emitted whenever the card has selected a target.
