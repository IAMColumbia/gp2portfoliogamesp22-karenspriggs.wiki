**Dependency Handling:**
* Right now a lot of stuff doesn't need Unity so the dependency is actually pretty good yay.
* Most of the stuff actually dependent on Unity is related to the UI.

**Design Patterns:**
* I used the flyweight factory pattern and command pattern mainly. 
* I used the factory pattern to get pretty much anything from monsters to plants and more. Cool pattern. 
* I used the command pattern when it came to player input either moving around or selecting moves in battle.
* Singleton design pattern for a lot of classes like the game manager, player, etc

**Game Structure:**
* Game is in the same scene because Jeff told me to but also it makes it easier since then I don't have to have things communicate with each other between scenes.
* There are different managers that handle different aspects of the game, which helps a lot with separation of concern.

**Further Development:**
* More sprites for props to make the farm more visually interesting (like a fence around the plots, some trees).
* Instead of UI buttons, menus for shops come up when the player hits a button close to something in the scene.
* Abstract out existing scripts out more for better SOLID principle following.
* Polish battle UX, it needs to look more interesting.
* Disable a monster when they die so the player cannot use them in battle (but can heal them later).