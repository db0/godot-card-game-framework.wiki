**Inherits:** Area2D

## Description

The CardContainer is meant to have Card objects as children and arrange their indexing and visibility

## Methods

### Array get_all_cards()

Returns an array with all children nodes which are of Card class

### int get_card_count()

Returns an int with the amount of children nodes which are of Card class

### Card get_card(int index)

Returns the Card object at given index position

### int get_card_index(Card card)

Returns the index of the provided Card object passed.

### Card get_random_card()

Returns a random Card object among the children nodes

### int translate_card_index_to_node_index()

Translates a requested card index, into node child index

### void shuffle_cards()

Rearranges hosted card objects randomly
