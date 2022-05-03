Dependency Handling:
- The dependencies have remained the same as from the vertical slice, where the UI is dependent on Unity but nothing else is.

Design Patterns:
- I used the flyweight factory pattern and command pattern mainly.
- I used the factory pattern to get pretty much anything from monsters to plants and more. Cool pattern.
- I used the command pattern when it came to player input either moving around or selecting moves in battle.
- Singleton design pattern for a lot of classes like the game manager, player, etc

Game Structure:

- The game is still structured the same way as it was in the vertical slice, with everything being in one scene and the game objects/UI being disabled and enabled at appropriate times.

Further Development:
- Polishing UI
- Possibly adding animations for battle screen
- Make it so the enemy has a beefy version of the monster the player gets for beating them
- Add audio
