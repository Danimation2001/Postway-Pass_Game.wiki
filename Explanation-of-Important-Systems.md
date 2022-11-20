This page documents the inner workings of the game and how everything functions internally including a short explanation of each important script and custom component.

# Movement and Control
For this project we are using the new **_Unity Input System_** as it is more robust and easier to use once understood compared to the old input system. We can easily add new actions and new bindings to existing actions, implement support for other controllers and gamepads besides keyboard and mouse, and we can also let the player set their own custom, persistent bindings if they wish.

### Base
The player controller uses rigidbody physics to move around, allowing it to automatically interact with the world in a physically accurate way. The player is also kept upright by using a physical "spring" system which also allows them to climb ramps and stairs easily. The player moves with the W, A, S, and D keys on the keyboard or the arrow keys. If a gamepad is used instead, the left joystick moves the player.

### Camera
The camera is controlled using the **_Cinemachine_** system. This system makes it easy to implement camera collision, movement, and other behaviour without the need of much scripting work. The camera follows a set transform on the player and orbits around it using the input from the mouse delta. If the game is using a gamepad for input instead, the orbit uses the right joystick.

# Enemies
Each enemy type is a prefab object that is placed in the scene by a level designer. They have two main scripts to control their behaviour.

# Collectables
Collectables are quite simple mechanically. There's a **_Sphere Collider_** and a **_Rigidbody_** component to register collisions and when a player collides with it, the **_Game Manager_** adds one to its potion or mail count dependant on the object collected and the object is destroyed in the world. Each instance of a collectable has a unique ID property to identify each specific item in the scene. This ID **_must_ be unique** for every enemy as the **_Game Manager_** needs to use this ID in order to figure out which items have already been collected and in turn - deactivate them from the scene when the scene is loaded.

# Combat

### Battle System
This system uses a beatmap file to spawn notes for the player to hit. The beatmap is a list of note positions and timings that the system reads to populate its internal lists of notes. Notes are spawned at the top of the screen and are attached to a parent object that moves down the scene at a speed set by a designer. If these notes reach a collider below the screen, the game destroys them and declares a miss. The player needs to hit the button associated with each note when they reach the strike zone/arrows at the bottom of the screen.

[RhythmGE](https://github.com/MadL1me/RhythmGE) is used to create the beatmaps for this project.

### Game Over
This is a canvas that is placed in the combat scene. It displays all elements for the game over screen and controls what the player can do next. The "retry" button will reload the last overworld scene the player was in with all of their previous progress retained such as their position, puzzles, and collectables. The "quit" button loads back to the main menu scene.

# Pause Menu
This is a canvas prefab that contains the pause menu that appears when pressing the pause button. It sets the game's scaled time to 0, freezing it whilst the menu is open.

# Game Manager
The **_Game Manager_** is very important to the game. It is a singleton and so only one exists when the game is ran, regardless of the scene. This makes it a very useful tool for holding important or persistent information between scenes and in all states of the game. It is also statically instanced, making it very easy to get and set information in the **_Game Manager_** from any script (by using `GameManager.Instance`) without needing to reference it first.

It holds information such as which enemies have been defeated, which mail has been collected and how much the player is currently holding (same with potions), which enemy the player has encountered when they enter combat, where the player was before they entered combat, and much more.

# Scene Loader
This object and script manages scene transitions. By using the child **_Canvas_** we can animate all kinds of scene transition effects that play between scene changes. The **_Scene Loader_** is a prefab and it needs to be placed in every scene that we transition to (basically every scene).