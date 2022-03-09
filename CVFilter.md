<!-- Auto-generated from JSON by GDScript docs maker. Do not edit this document directly. -->

# CVFilter

**Extends:** [Reference](../Reference)

## Description

This class stores a filter for the Card Viewer
and is responsible for doing comparisons of expressions

## Property Descriptions

### property

```gdscript
var property: String
```

- **Setter**: `set_property`

The property of a card this filter is checking against

### operator

```gdscript
var operator: String
```

- **Setter**: `set_operator`

The property of a card this filter is checking against
an operator is either:
* : – equals
* ! – different from
* < – less than
* > – more than

### expression

```gdscript
var expression
```

- **Setter**: `set_expression`

The property of a card this filter is checking against
an operator is either:
* : – equals
* ! – different from
* < – less than
* > – more than
The expression can either be a integer, or a regex

### type

```gdscript
var type: String
```

The property of a card this filter is checking against
an operator is either:
* : – equals
* ! – different from
* < – less than
* > – more than
The expression can either be a integer, or a regex
The type of filter this is. It will only be an int, if the
property being compared is a number

## Method Descriptions

### set\_property

```gdscript
func set_property(value) -> void
```

Setter for property var

### set\_operator

```gdscript
func set_operator(value) -> void
```

Setter for operator var

### set\_expression

```gdscript
func set_expression(value: String) -> void
```

Setter for expression var

### assess\_card\_object

```gdscript
func assess_card_object(card_object: CVListCardObject) -> bool
```

Compares the provided DBListCardObject against this filter

Returns true if this filter matches the card_properties, else returns false

### compare\_regex

```gdscript
func compare_regex(value) -> bool
```

Compares regex based on the operator provided to this filter