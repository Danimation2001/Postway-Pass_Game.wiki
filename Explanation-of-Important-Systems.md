This page documents the inner workings of the game and how everything functions internally including a short explanation of each important script and custom component.

# Movement and Control
For this project we are using the new **_Unity Input System_** as it is more robust and easier to use once understood compared to the old input system. We can easily add new actions and new bindings to existing actions, implement support for other controllers and gamepads besides keyboard and mouse, and we can also let the player set their own custom, persistent bindings if they wish.

### Base
The player controller is a modified version of the **_Starter Assets Third-Person Character Controller_** asset. This controller uses the built-in Unity **_Character Controller_** component for movement as we don't need a great deal of physics interaction from the player besides simple gravity, and being able to reliably scale stairs, ramps, and move predictably and precisely is of greater importance in this game. The player moves with the W, A, S, and D keys on the keyboard or the arrow keys. If a gamepad is used instead, the left joystick moves the player.

### Camera
The camera is controlled using the **_Cinemachine_** system. This system makes it easy to implement camera collision, movement, and other behaviour without the need of much scripting work. The camera follows a set transform on the player and orbits around it using the input from the mouse delta. If the game is using a gamepad for input instead, the orbit uses the right joystick.

### Leaning Animator
The player controller contains a **_Leaning Animator_** component from **_FImpossible Creations_**. This component adds some flair to the movement of the character by procedurally animating the character to lean in the direction of movement or when accelerating, as well as tilting the player when standing on slopes. The component is easily tweakable to our needs for either subtle or very exaggerated movement effects.

# Enemies
Each enemy type is a prefab object that is placed in the scene by a level designer. They have two main scripts to control their behaviour.

### Controller
This script controls the movement of the enemy and how it behaves in the world. It utilizes the **_NavMeshAgent_** component attached to the object to move the enemy to different targets in the world. It has two states: **wandering**, and **chasing**.

When the enemy is **wandering**, it picks a random point on the **_NavMesh_** within a defined radius of its inital position and moves towards it. It will then wait for a couple of seconds before picking another point to move to. The enemy will repeat this cycle indefinitely as long as it is in its wandering state. If a player enters the enemy's detection radius, the enemy will enter a **chasing** state. It will chase the player as long as they remain inside the detection radius but will return to wandering if the player manages to leave it.

### Enemy
This script handles some logic for entering combat and also holds some important information for the **_Game Manager_** to access. The enemy has a kinematic **_Rigidbody_** component for the purpose of collision detection and a **_Sphere Collider_** to act as a trigger to start combat.

Each instance of an enemy has a unique ID property to identify each specific enemy in the scene. This ID **_must_ be unique** for every enemy as the **_Game Manager_** needs to use this ID in order to figure out which enemies have already been fought and defeated and in turn - deactivate them from the scene.

Each enemy has an additional **combat** prefab that they need to reference in order for the **_Game Manager_** to tell the **_Battle System_** which object to instantiate when combat begins.

# Collectables
Collectables are quite simple mechanically. There's a **_Sphere Collider_** and a **_Rigidbody_** component to register collisions and when a player collides with it, the **_Game Manager_** adds one to its potion or mail count dependant on the object collected and the object is destroyed in the world. Collectables have an almost identical ID system as the enemies for the same reason and thus each instance of a potion or mail also needs a unique ID when placed.

# Combat

### Battle System
This system manages the state and flow of combat in the game. It contains a reference to the prefab enemy that should be spawned, the combat state (turn), who is dead, and various other objects in the scene that it needs control over.

### Battle HUD
This is a script that controls many UI elements in the scene to make sure they display the correct information and animate correctly.

### Beat System
This object and script is a child of the "Beat Cam", a camera that overlays the various sprites used for the rhythm combat mechanics onto the screen. The **_Beat System_** controls all aspects of of this mechanic such as where to spawn notes, beat patterns for both the player and enemy, and various animation systems associated with them.

### Game Over
This is a canvas that is placed in the combat scene. It displays all elements for the game over screen and controls what the player can do next. The "retry" button will reload the last overworld scene the player was in with most of their previous progress removed such as their position, defeated enemies, and collectables. The "quit" button loads back to the main menu scene.

# Pause Menu
This is a canvas prefab that contains the pause menu that appears when pressing the pause button. It sets the game's scaled time to 0, freezing it whilst the menu is open.

# Game Manager
The **_Game Manager_** is very important to the game. It is a singleton and so only one exists when the game is ran, regardless of the scene. This makes it a very useful tool for holding important or persistent information between scenes and in all states of the game. It is also statically instanced, making it very easy to get and set information in the **_Game Manager_** from any script (by using `GameManager.Instance`) without needing to reference it first.

It holds information such as which enemies have been defeated, which mail has been collected and how much the player is currently holding (same with potions), which enemy the player has encountered when they enter combat, where the player was before they entered combat, and much more.

# Scene Loader
This object and script manages scene transitions. By using the child **_Canvas_** we can animate all kinds of scene transition effects that play between scene changes. The **_Scene Loader_** is a prefab and it needs to be placed in every scene that we transition to (basically every scene).