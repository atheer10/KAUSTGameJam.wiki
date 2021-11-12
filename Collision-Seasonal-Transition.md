This applies to platforms, obstacles, and ground.

# Constant

Their sprites can change with seasons, but the player can always collide with them regardless of season.

- Start with a [Seasonal Object](https://github.com/atheer10/KAUSTGameJam/wiki/Visual-Season-Transition#seasonal-sprites) prefab.
- Add the "Ground" tag (so the player can jump on them).
- Add a collider.

![Ground](https://snipboard.io/FeSrqa.jpg)

# Seasonal

Their sprites can change with seasons, and their collider is only active in one of the seasons.

- Follow the same steps as above.
- Add the "Interactable Object" component.
- Set "Collider On Spring" if the collider is active in the spring. Unset it if it's active in winter.

![Seasonal Platforms](https://snipboard.io/9IL6au.jpg)