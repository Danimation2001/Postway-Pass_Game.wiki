✒️under construction subject to change ✒️

# Overview 
**_Postway Pass_** is a 3rd-person 3D action exploration game with a groovy twist! The main gameplay is centered around exploring each level to find and retrieve lost mail scattered around while encountering various foes along the way. The player plays as Ollie, half owl-half cat creature who works at a post office.


# Design Pillars
1. Go at your own pace
2. Adventurous 
3. Cute & Mysterious

# Genre
Postway Pass is an Adventure Rhythm turn-based RPG where players are encouraged to explore their surroundings and transverse through treacherous lands to find and collect mail. Enough mail needs to be collected in order for the player to progress to the next level, and each level has 3 'golden' mail that act as special items and when collected, open to reveal little exchanges between random people showing little humorous tidbits of their life. In order to find enough mail, the player must search all over the map and defeat the spirits that plague that levels in a turn-based beat style combat. Postway Pass is a cute, fun and dynamic game that over time unfolds to reveal a complex world and the spirit enemies past lives. Hidden mail reveals secrets and as the player progresses through the game they begin to uncover the world around them. 

# World-Building and Narrative
Postway Pass is set in a neo-futuristic world with creatures and spirits roaming the earth. The game begins with Ollie, shown working his 9-5 job at the post office. His manager, Wilbur the Elden Owl, tasks him with the job to collect mail from mischievous little spirits who have stolen them from mailboxes and hid them all around the world. The post office acts as a main portal area, similar to that of Crash Bandicoot. The post office has access to many doors that act as 'portals' to the next level. Each level is set around a specific season, with floating islands, mazes and towers. The levels are built around the seasonal theme, fitting both the colour palette and aesthetic of the respective season. The player must navigate around the level, finding access to the next island or exploring to collect mail and defeat enemies. 

# Mechanics & Systems

## Ink / Health 
The parameter **_Ink_** functions as both the player's health bar and a resource to manage as combat skills rely on it as a form of "mana". During combat the ink bar will deplete by a small amount whenever the player selects an ability during their ***attack*** phase, and damage dealt by enemies will also deplete it. Players may replenish their ink bar during combat with ink crystals that serve as "potions". These crystals can be found and collected out of combat in the overworld while exploring. 
<img width="293" alt="Ink" src="https://user-images.githubusercontent.com/101618668/167266955-2593ec1a-27b2-4fd7-b38b-aeae8ba34973.png">

## Mail

Mail is strewn all around the game levels, in both plain sight and meticulously hidden. In order for the player to complete the level, they must retrieve atleast the minimum amount of mail necessary to move forward. Each level also contains an additional 3 'golden' mail which are not necessary to collect but help the player gain a sense of completion while also revealing a more subtle look into the narrative of the game. When interacted with, the golden mail opens as a pop up to reveal a letter of an exchange between two people. The letter may contain stories, humour, tidbits of their life or even deep dark secrets that may expose them as an enemy of the state. Who knows. The letters help the player to uncover the story and narrative of the game, allowing them to gain a deeper, richer understanding of the world in which Postway Pass is set. 
<img width="241" alt="Mail" src="https://user-images.githubusercontent.com/101618668/167266939-41157651-7105-4142-b69f-95323629ec5f.png">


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
Map levels are designed around the four seasons: Winter, Spring, Summer and Autumn. Props and aesthetics are designed with this theme in mind. The first testing level is focused around the Autumn season, with trees coloured in bright oranges, reds and yellows. The enemies are inspired by the Autumn motif with the similar autumn colour palette.


The maps for each level are set up in a maze and jungle gym type layout, where players have to navigate around the map to figure out where they should go next. There are various floating islands and the player must find a way to travel to the next island. The islands are connected via tower bridges or platforms. Various barriers make transversing the map difficult and provide a level of difficulty for the player. For example, platforming across islands and across towers is a skillful task and if the player does not plan accordingly they will fall and die. Enemies are spread randomly throughout the map and are often 'protecting' the mail that needs to be collected. For players to be able to collect the mail they first need to defeat the enemy. 

# Project Scope
## Semester 1
Semester One will be spent building a foundation for the game. Basic things such as getting mechanics working, creating a foundational combat system, simple 3d models and simple world layout will be the core objectives for first semester. By the end of the semester, the final product will be a Minimum Viable Product (MVP) that is most importantly, functional. The second semester will be spent tweaking and polishing the game but the first semester is really focused on creating a working prototype. 