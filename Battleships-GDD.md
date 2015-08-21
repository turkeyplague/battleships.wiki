#Welcome to the battleships wiki!

##Team and Title Details
**Team Members:**
Nicholas Coetzee, Hayden Witting and Andrew Hill  
**Game Title:**
Battleships
##Overview of the gameplay.

**Short Description of the Story**: A naval battle during world war 1 (based on the time the paper game was invented)

**Target Platform:** Tablets, they would make a game of this type intuitive and easy to play

**Visual Style:** Somewhat realistic, with 3D ships that bob around on a dynamically animated ocean, while still conforming to the rules of the game. This would take advantage of the latest hardware available on tablets, and would look impressive and appealing.

**Audio style:** Militaristic band music, marching anthems


##Gamescreens and flow.
[[ui.png]]

##UserInterface
The Battleships gameplay interface takes care of most of the UI components. The player is able to select target cells and to launch a missile; a hit will indicate whether or not the shot wa successful and play the appropriate sound. This will end the turn and a message will display to indicate that it is the opponent’s turn. A successful hit from the opponent will cause an explosion to display on the ship that was hit, else it will create a splash to indicate a miss.

##Gameplay
**Set Up:**
Players set up their boards secretly, placing the five ships in any horizontal or vertical manner they choose, so long as the ships do not overlap.  

**Play:**
Players take in turns selecting cells on the board that they think may contain a section of their opponents ships. If a player successfully chooses a cell containing a ship, the game will display the word “HIT!” and register that cell as a ‘hit’ cell on both player’s screens. A hit ship will be displayed by a damaged ship section of the appropriate type. If a player chooses a cell that is empty, the game will display the word “MISS!” and register that cell on that player’s screen as a ‘miss’.

A ship that has all of it’s sections ‘hit’ will be declared ‘sunk’. At this point the game will display the words “SHIP SUNK!” to alert the player that the ship has had all of its sections destroyed. This information can be useful to players as they will be able to design their ship layouts in such a manner as to confuse their opponent about which direction their ships are arranged (such as placing two ships perpendicular so as to convince their opponent that they have destroyed a larger ship than expected, given that they have also hit the adjoining section of the other ship).

Play will continue until one player has no more surviving ships, at which point the game will display the respective “WIN!” and “LOSE!” on the player’s screens.
##Assets:
**Images:**
Ship front section, ship middle section, ship rear section, successful hit, failed hit, grid cells, explosion anim frames, damage overlay (shows player destroyed sections), game boarder (shows A-J down, 1-10 across), cell highlight (shows selected cell, shows ‘miss’ cells).  

**Sounds:**
Bomb drop, water splash, explosion, background music, title screen music, victory/lose music.