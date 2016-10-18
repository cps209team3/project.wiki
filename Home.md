![Squatty](file:///C:/Users/Hayes%20Family/Documents/C++%20Projects/teamProject/Squatty.png)# Welcome to the CpS 209 team 3 project home page!
##Introduction
This game is a platforming game similar to Mario or Sonic. These games, and ours, will include a player who moves horizontally and vertically in two dimensions by jumping and running in order to collect coins and achieve the highest score. There will be several levels of difficulty, which the user will play through and complete. The highest scores will be saved and displayed at the end of each game. 

##Details
The game will open with a home screen, where the user can click "start game", view top scores in the game,
view the "how to play" screen, and in later versions, select the number of players. When the user clicks "start game"
they are given a choice of difficulty, which adjust the number of obstacles, the size of platforms, and time to finish the levels. The player will start the game with a character on one side of a map, on the ground, in two dimensions. Their objective is to avoid obstacles, which can be spikes, enemies etc., collect objects that have point values, such as rings or coins, and make it to the finish in the allotted time. The quicker this is done, the higher the player's score. The player will be able to jump vertically, and move left and right along the course. The game will require them to avoid certain obstacles and jump from platform to platform to make it to the finish. Later versions of the program will include moving platforms, enemies, obstacles, and helpful items to be picked up. When the user completes a level, or dies or runs out of time, the game will display a screen alerting the user of their success or failure. If their score is among the top 10, they will enter their initials and the game will save that score. The user will also be offered the option in later levels to save and load game states.

##Grade Levels:
### C level
- Cheat mode: invincibility, skip to locations in level, spawn enemies/items (A level)
- Levels of difficulty: easy, medium, hard - more obstacles, smaller platforms 
- Scoring based on speed, collectibles
- Help/how to play screen
- Top scores of players
- Home screen links to play, help screen, top scores screen
- Platform: program will run on Linux VM
- Screen moves simultaneously with character (character is centered horizontally on the screen)
- Character animated with movement

### B level
- Save/Load feature: user will be save and load the state of the game
- Items: user will be able to pick up different items

### A level

- Enemies: enemy objects will move independently around the environment, endangering the user's character
- Moving platforms: platforms that change their position on the x or y coordinates 

### Bonus
- Multiplayer networking 
- Platform: program will run on Linux and Windows (without Qt installed)
- Screen moves when character moves close enough to either side of the window
- Sound effects
- More levels: A "world" of levels the user can progress through, or a list of levels randomly chosen from
