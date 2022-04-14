This page documents the inner workings of the game and how everything functions internally including a short explanation of each important script and custom component.

# Movement and Control
For this project we are using the new Unity Input System as it is more robust and easier to use once understood compared to the old input system. We can easily add new actions and new bindings to existing actions. This system also makes it easy to implement support for other controllers besides keyboard and mouse and we can also let the player set their own custom bindings if they wish.

### Base
The player controller is a modified version of the Starter Assets Third-Person Character Controller asset. This controller uses the built-in Unity Character Controller component for movement as we don't need a great deal of physics interaction from the player besides simple gravity, and being able to reliably scale stairs, ramps, and move predictably and precisely is of greater importance in this game. The player moves with the W, A, S, and D keys on the keyboard or the arrow keys. If a gamepad is used instead, the left joystick moves the player.

### Camera
The camera is controlled using the Cinemachine system. This system makes it easy to implement camera collision, movement, and other behaviour without the need of much scripting work. The camera follows a set transform on the player and orbits around it using the input from the mouse delta. If the game is using a gamepad for input instead, the orbit uses the right joystick.

### Leaning Animator
The player controller contains a Leaning Animator component from FImpossible Creations. This component adds some flair to the movement of the character by procedurally animating the character to lean in the direction of movement and when accelerating as well as tilting the player when standing on ramps. The component is easily tweakable to our needs for either subtle or very exaggerated movement effects.

### IK Feet
This script allows the feet of the player to utilize inverse-kinematics for animation. We use this system in order to make the player character appear more natural and create immersion in the world by making the character's feet conform to the surface they are standing on. This effect is very noticable when standing on uneven ground or on slopes.

# Enemies
Each enemy type is a prefab object that is placed in the scene by a level designer. They have two main scripts to control their behaviour.

### Controller


### Enemy