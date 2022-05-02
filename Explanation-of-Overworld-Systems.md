This page documents the inner workings of the game and how everything functions internally including a short explanation of each important script and custom component.

# Movement and Control
For this project we are using the new **_Unity Input System_** as it is more robust and easier to use once understood compared to the old input system. We can easily add new actions and new bindings to existing actions, implement support for other controllers and gamepads besides keyboard and mouse, and we can also let the player set their own custom, persistent bindings if they wish.

### Base
The player controller is a modified version of the **_Starter Assets Third-Person Character Controller_** asset. This controller uses the built-in Unity **_Character Controller_** component for movement as we don't need a great deal of physics interaction from the player besides simple gravity, and being able to reliably scale stairs, ramps, and move predictably and precisely is of greater importance in this game. The player moves with the W, A, S, and D keys on the keyboard or the arrow keys. If a gamepad is used instead, the left joystick moves the player.

### Camera
The camera is controlled using the **_Cinemachine_** system. This system makes it easy to implement camera collision, movement, and other behaviour without the need of much scripting work. The camera follows a set transform on the player and orbits around it using the input from the mouse delta. If the game is using a gamepad for input instead, the orbit uses the right joystick.

### Leaning Animator
The player controller contains a **_Leaning Animator_** component from **_FImpossible Creations_**. This component adds some flair to the movement of the character by procedurally animating the character to lean in the direction of movement or when accelerating, as well as tilting the player when standing on slopes. The component is easily tweakable to our needs for either subtle or very exaggerated movement effects.

### IK Feet
This script allows the feet of the player to utilize inverse-kinematics for animation. We use this system in order to make characters appear more natural in the world by making the character's feet conform to the surface they are standing on. This effect improves the player's immersion and is very noticable when standing on uneven ground or on slopes.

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
Collectables are quite simple mechanically. There's a **_Sphere Collider_** and a **_Rigidbody_** component to register collisions and when a player collides with it, the **_Game Manager_** adds one to its potion or mail count dependant on the object collected and the object is destroyed in the world. Collectables have an almost identical ID system to the enemies for the same purpose and thus each instance of a potion or mail also needs a unique ID when placed.

# Game Manager
The **_Game Manager_** is very important to the game. It is a singleton and so only one exists when the game is ran, regardless of the scene. This makes it a very useful tool for holding important or persistent information between scenes and in all states of the game. It is also statically instanced, making it very easy to get and set information in the **_Game Manager_** from any script (by using `GameManager.Instance`) without needing to reference it first.

# Scene Loader
This object and script manages scene transitions. By using the child **_Canvas_** we can animate all kinds of scene transition effects that will play between scene changes. The **_Scene Loader_** is a prefab and it needs to be placed in every scene that we want to transition to (basically every scene).