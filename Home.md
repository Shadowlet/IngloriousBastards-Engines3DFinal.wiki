# Balloon Hop - Game Design Document
**Intended Platforms:** Windows PC

**Target Audience:** Everyone

**Genre:** Arcade, Platformer
## Group Members
* Jaimeson - Balloon Spawner Grid / Lava Floor
* Jeffrey - Player Character
* Zachary - Game Management / UI / Score. Filling out extra responsibilities.
## Game Overview
The player controls Balloon Man from a third person perspective. They will have to bounce off of balloons in order to not fall into the lava floor.
## Plot & Setting
Balloon Man love balloons. One day a mysterious individual invites him out to test a new attraction they have been working on. The Balloon Spawner 2.0 is a machine that infinitely spawns balloons out of thin air in a grid-based layout. Balloon Man, jumping for joy can't wait to test it and hops in immediately. The kicker for is that once someone enters the arena they can never leave. As he is about to start, a floor of lava opens up underneath him and Balloon Man starts to realize the situation he is in. To add to his peril, _Jump Around_ from the _House of Pain_ plays in the background. The only thing Balloon Man can do is bounce off the rising balloons to survive this endless nightmare.
## Core Gameplay
### Movement: 
The player will start and have general movement. Once they are in the air, only momentum will guide in a direction. If player bounces off a balloon will keep and gain more momentum, they do not have the freedom to change their direction except for one circumstances which is explained below.
### Mechanics:
These two mechanics give the player freedom in the air so they don't go in one direction endlessly. Both abilities have one shared use, the player won't be able to use one after another.
* **Dash** - The player can input the dash button in order to push themselves the direction they are and reset/lower their velocity
* **Jump** - The player can input the jump button to get a small hop in the air. They will still fly in the same direction
* **Balloon Bounce** - This is really important as the previous two listed only have one shared use. When the player bounces off of a balloon they will regain the abilities to use both again
## Environment
### The player (Balloon Man):
Balloon Man has no air control except for the two abilities he has been granted
### Balloons:
These will spawn out of boxes at the bottom and will pop if touched by the player and make them bounce. Otherwise, they will pop after a certain amount of time
### Lava Floor:
This is basically the kill zone and will kill the player if the two make contact
## Input Management
* WASD Keys - Controls the player movement on the platform before playing the game
* Mouse - This rotates the player and player camera
* Shift Key - Dash Button
* Space Key - Jump Button
## Menu / User Interface
Balloon Hop starts with a title card and a start button, accompanied by the game's theme song, _Jump Around_. Once the player click on the start button, the gameplay starts with Balloon Man on a platform with balloons starting to rise. In the game UI, there is a balloon counter in the top left corner, which displays how many balloons he popped. There is also a 'jump' and 'dash' icon, abilities to aid Balloon Man's survival. Should Balloon Man die, the game scene will switch to a score screen, tallying up the number of balloons popped, the highest combo counter, and how long Balloon Man survived. These three are calculated, then the total score will be displayed to the player.