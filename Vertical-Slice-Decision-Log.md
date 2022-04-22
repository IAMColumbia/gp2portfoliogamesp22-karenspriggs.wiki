**Limitations:**
* I am not sure if my structure limits my game, as I have not encountered any roadblocks in that regard yet. Perhaps I will later as I start working on the MVC.

**Patterns Changing Structure:**
* The ability to use the singleton pattern has shaped how most of my scripts work, since they use references to the singleton shared instance to do many things. Otherwise, I would probably have to make more things Monobehaviors since I would have to set up those references in the inspector.
* The factory pattern has really helped with this one, especially since there are so many things that I can use it for. It lets me basically have a database of all the monsters, plants, and moves that are in the game that can be pulled from the factory.

**Dependencies:**
* A lot of the dependencies on Unity are related to the UI (and those scripts are my least favorite honestly they feel gross). I'm not sure how to fix that since the way the scripts are written is because they are meant to work with Unity's UI system.