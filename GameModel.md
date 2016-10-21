![](https://github.com/cps209team3/project/blob/master/ClassDiagram.png)

# HishScore
This class loads, saves, and updates high scores.

* vector<int> scores - holds high scores
* vector<string> names - holds high score names

* void loadScores() - loads high scores from a file
* void saveScores() - saves high scores to a file
* void newHighScore(int) - adds a new high score
* int getScore(int) - retrieves the score in position <int>

# LoadSave
This class loads and saves the current state of a program.

* static LoadSave* loadsave - instance of loadsave

* void load(string filename) - loads the game saved in <filename>
* void save(string filename) - saves the game in <filename>

# CollisionDetails
This class stores all the details about collision between two objects

* int overlapX1 - the x where the overlap begins
* int overlapX2 - the x where the overlap ends
* int overlapY1 - the y where the overlap begins
* int overlapY2 - the y where the overlap ends
* Object* collided - the object that was collide with

# World
This class keeps a collection of Objects.

* vector<Objects *> Objects - stores a collection of all the objects in the world except the player
* Player* player - the player of the game

* void reset() - resets all the items in the world

# Object
This class is an abstract class which all the other objects inherent from.



# Player
This class descends from Object class and it represents.