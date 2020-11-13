**Inherits:** Area2D

## Description

A basic card object which includes functionality for handling its own placement and focus.

## Methods

### void reorganizeSelf()

Moves the card to the right position in the hand.

### void moveTo(Node targetHost, int index, Vector2 boardPosition)

Arranges so that the card enters the chosen container. Will take care of interpolation.

If the target container is the board, the card will either be placed at the mouse position, or at the 'boardPosition' variable if it's provided

Index determines the card's position among other cards. Only really useful for pile placement.

### int get_my_card_index()

Returns the Card's index position among other card objects

### int rotate_card(int rot, bool toggle = false)

Rotates the card `rot` degrees. If toggle is set to true, and the position is already at the specified position, it will be turned upright
