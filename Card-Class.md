**Inherits:** Area2D

## Description

A basic card object which includes functionality for handling its own placement and focus.

## Properties

### bool is_attachment

If true, the card can be attached to other cards and will follow their host around the table. The card will always return to its host when dragged away.

### Card target_card

Specified a card object with which to interact in the future.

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

### void initiate_targeting()

Will generate a targeting arrow on the card which will follow the mouse cursor. The top card hovered over by the mouse cursor will be highlighted and will become the target when complete_targeting() is called

### void complete_targeting()

Will end the targeting process. The top card which is hovered (if any) will become the target and inserted into the target_card property for future use.