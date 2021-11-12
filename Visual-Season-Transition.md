# Usage

## Transition Speed
The speed is controlled by the TransitionMask animator.

Select the transition in the animator (the white arrow), and change Transition Duration.
![Transition Speed](https://snipboard.io/PYmVxW.jpg)

## Seasonal Sprites
Each "Seasonal Object" has two sprites. One for winter and one for spring.

![Winter Sprite](https://snipboard.io/6nRql0.jpg)

The position, scale, and rotation is controlled by the parent object (not the objects called Winter / Spring).

The sorting layer is also controlled by the parent object using a Sorting Group.

The layers are:

- Environment/Background: Objects that should behind everything else.
- Environment/Foreground/Front: Objects that should be above the background, but behind the player and other objects.
- Environment/Foreground/Back: Objects that should be above the background, and above the player and other objects.

![Sorting Group](https://snipboard.io/dsko9G.jpg)

# Technical