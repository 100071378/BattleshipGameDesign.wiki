# Team and Title Details
![](wiki/title.PNG)
# Overview of the gameplay
***
## Brief Description
Battleship is a board game for two players with grid system layout which is labelled with coordinates. Each player places their ships on their own grid layout and both player will take turns calling out a coordinate on the other player's grid in an attempt to identify/hit a square that contains opponent's ship.To become the winner of this game, a player must be the first to sink all 5 of his opponent's ship.

## Target Platform
The target platform for this game would be PC

## Visual Style & Audio Style
A minimalistic and simple Visuals are aimed to be used for the ease of gameplay
An appropriate game sound of Battleships are aimed to be used to provide somewhat realistic gameplay experience

# Game screens and flow
***
_![](wiki/screenflow.jpg)_

At the start of the game there will be an intro/splash screen with the image of the battleship and the title as an animation while 'WW2' music is playing on the background. Later then players are asked to click 'Start' in order to proceed to the Main Menu.

Main Menu layout:
* New game (begins a new game)
* Settings (opens settings menu)
  * Settings menu has the option to edit 'SFX Volume' and 'Background Music Volume' in which both has a volume sliding bar. We planned to include a setting option for the resolution too if our knowledge gap is not too far. Settings menu also has a 'Back' button to navigate to Main Menu.
* High Score (display best 5 high scores)
  * 'Back' button is included in High Score page to navigate back to Main Menu
* How to Play (opens 'How to Play' screen)
  * How to Play screen has a set of instruction in text format to inform player about the game-play of Battleship. A 'Back' button is also added in to navigate back to Main Menu.
* Exit (to end the program)

In the midst of a game-play should a player ever choose to pause the game, a pause button can be found on the top left corner of the game screen. When clicked a pause menu will pop-up.

Pause Menu layout:
* Resume (continues the game-play)
* Settings (opens up the settings menu)
* How to Play (opens up 'How to Play' screen )
* Quit (exits the game and goes to Main Menu)

Upon completion of the game, player is shown a notification to inform whether he won or lose (considering special animation). The player is then redirected to the High Score screen or the Main Menu screen depending on the victory of lost of the game by the player.

# User Interface
***
### The Intro/Splash Screen
![](wiki/introscreen.jpg)
Above is the screen that appears when the game is executed.

In the early design the main game interface consists of two sections. Player's Side and Player's Enemy Side. Each side has a matrix styles grids in which players can deploy their ships during the 'Prep session' of the game. Each of the grids have certain coordinates and the coordinates are labelled around the grid. Players can mark and shoot the specific grid box using coordinates as reference (Each player cannot see their enemy's ships).

At the sides of the grid layout there is a panel that will indicate the status of each player's ship. It shows which ship is operational and which got destroyed.

Below is the prototype of the User Interface. Final UI is expected to be released after extensive design research and tweaks.
![](wiki/protoui.jpg)

# Gameplay
***
The Battleship board ship have 2 different game play stages which is preparation and in-game stage.
Preparation of the game
There should be two different players that have their own game target that is facing away from each other. The player should not be able to see your opponent’s hidden fleet. Next, the player should hide all the ships secretly somewhere on their target map. Each ship must be pushed through the holes on the ocean grid by using the pegs on the ship. All holes on the ships must align over the holes of the ocean board. The ship can be only locate horizontally and vertically but not diagonally on your ocean. When all ships have been placed on the map and each player announces that they are ready to start the game, the game begins. Changing position of the ships during the game is prohibited.

During the game 
Each player has to calls out one coordinate show on the map each turn in attempt to hit one of their opponent’s ships. To “hit” one of the opponent’s ships, player must call out a letter and a number of where you guess the opponent's ships is located, for example "location 9C". When a "shot" is made, the opponent must immediately respond to the shot by calling out “hit” or “miss.” If one of the ships gets hit, place a red peg over the hole location on your ships that was called out. If the shot made succeed hit an opponent, mark a red peg as an indicator or a white peg when you miss the target on your target grid located on the lid or the vertical divider between you and your opponent. This will help you to keep track of your hits and misses during the game.
When all holes on a ship have been filled with red pegs, the player have to announce which ship has sunk. The Battleship rules on successfully sinking a ship are as follows: Carrier – 5 hits, Battleship – 4 hits, Cruiser – 3 hits, Submarine – 3 hits, Destroyer – 2 hits. Cheating is prohibited if the player does not announce the sunken ship although it is already sank or even give the wrong information to another player as in announce the shot is missed although it has been hit.

# Asset
***
The following below are the asset that require in battleship:
1) both maps for ownself and opponents
2) an opening soundtrack for the game
3) the "bomb" sound effect when the ship is hit
4) the ships clipart
5) red and white pegs  