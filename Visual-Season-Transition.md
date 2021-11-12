# Usage

## Manual Transition

To trigger the transition manually via the inspector, use the TransitionController buttons.

This is useful when setting up the winter / spring sprites.

![Transition Buttons](https://snipboard.io/hI1PpQ.jpg)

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

## The Set Up

I used a SpriteMask for the transition.

The mask starts with scale 0, then using animations, it scales up to cover the level.

The winter sprites are set to be visible _outside_ the mask (so they are shown when the scale is 0).

The spring sprites are set to be visible _inside_ the mask (so they appear as the mask scales up).

## API

The mask is controlled with the script TransitionController.

### Events

Other scripts can hook onto the OnWinter and OnSprint events to respond to transitions.

### Fields

Other scripts can know the current state by checking IsWinter and IsSpring.

### Methods

Transitions can be triggered by calling Open (spring), Close (winter), or Toggle (flip).