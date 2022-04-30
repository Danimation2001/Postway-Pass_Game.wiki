✒️under construction subject to change ✒️

# Overview 
**_Postway Pass_** is a 3rd-person 3D action exploration game with a groovy twist! The main gameplay is centered around exploring each level to find and retrieve lost mail scattered around levels while encountering various foes along the way. Each level has a minimum number of mail that must be collected before the player can progress to the next one, as well as special bonus "gold" mail that can be found in more hidden areas.

# Mechanics & Systems

## Ink & Health 
The parameter **_Ink_** functions as both the player's health bar and a resource to manage as combat skills rely on it as a form of "mana". During combat the ink bar will deplete by a small amount whenever the player selects an ability during their ***attack*** phase, and damage dealt by enemies will also deplete it. Players may replenish their ink bar during combat with ink crystals that serve as "potions". These crystals can be found and collected out of combat in the overworld while exploring. 

## Combat
Players will encounter enemies throughout the level that will trigger a turn-based combat system with beats and timing as its main feature of skill checks. Combat functions in two phases:
* ⚔️ **Attack Phase:** the player has the option of choosing one action per attack turn from a list of abilities:
  * Attack - player inflicts damage on the target 
  * Buff - player buffs themselves for a higher damage output on their next attack phase
  * Weaken - player inflicts a move, causing the enemy to deal a lower damage output on its next turn 
  * Potion - player's ink (health) bar is replenished by an amount 
    * _this ability is only usable if the player has ink crystal potions that can be collected in the overworld during exploration_ 

* _Once an action is selected, the beat bar will appear for the player to perform the ability with the beat-based skill check_


* 🛡️ **Defense Phase:** This phase functions as a way for the player to avoid damage dealt by enemy attacks. Each successful beat the player hits is a point of damage that will not be dealt to them. Missing a beat results in the player's ink (health) being depleted by an amount, consecutive misses during a defense phase will lower player health significantly. 

![image](https://user-images.githubusercontent.com/101615171/166116373-011e6b12-40ae-4226-82c6-2743009af264.png)


# Level & Map Design
Map levels are designed around the four seasons: Winter, Spring, Summer, Autumn. Props and aesthetics are designed with this theme in mind 