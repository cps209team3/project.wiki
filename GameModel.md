![](https://cloud.githubusercontent.com/assets/22283396/20200900/274c52be-a782-11e6-9203-0b9775098c01.png)

# HighScore
This class loads, saves, and updates high scores.

### Variables 
* vector<int> scores - holds high scores
* vector<string> names - holds high score names

### Methods
* void loadScores() - loads high scores from a file
* void saveScores() - saves high scores to a file
* void newHighScore(int) - adds a new high score
* int getScore(int) - retrieves the score in position `int`

# LoadSave
This class loads and saves the current state of a program.

### Variables 
* static LoadSave* loadsave - instance of loadsave

### Methods
* void load(string filename) - loads the game saved in `filename`
* void save(string filename) - saves the game in `filename`

# CollisionDetails
This class stores all the details about collision between two objects.

### Variables 
* int overlapX1 - the x where the overlap begins
* int overlapX2 - the x where the overlap ends
* int overlapY1 - the y where the overlap begins
* int overlapY2 - the y where the overlap ends
* Object* collided - the object that was collided with

# World
This class keeps a collection of Objects.

### Variables 
* vector<Objects *> Objects - stores a collection of all the objects in the world except the player
* Player* player - the player of the game

### Methods
* void reset() - resets all the items in the world

# Object
This class is an abstract class which all the other objects inherent from.

### Variables 
* int x - x of the top left of the object
* int y - y of the top left of the object
* int width - the width of the object
* int height - the hight of the object
* QString image - the image associated with the object
* QLabel* label - label associated with the object

### Methods
* collisionDetails * checkCollision(Object *) - checks to see if two objects are colliding, returns null if did not collide
* void saveObject(fstream *) - saves an object to a file
* void loadObject(string) - loads an object from a string 
* void collide(collisionDetails *) - after an object has collided this method determines what happens

# Player
This class holds the object the player manipulates.

### Variables 
* int xSpeed - how fast a object is moving horizontally
* int ySpeed - how fast a object is moving vertically
* Item* currentItem - the item that the player currently possess

### Methods
* void jump() - preforms a jump by setting ySpeed to 10
* void moveRight() - performs a move to the right 
* void moveLeft() - preforms a move to the left
* void stopMove() - slows the player down unil xSpeed is 0

# Enemy
This class holds moving enemies that harm the player on collision.

### Variables 
* int speed - the speed the enemy moves at
* int damage - how much damage the enemy does

### Methods
* void move() - moves the enemy back and forth 

# Platforms
This class represents the platforms that the player stands on.

# MovingPlatform
This class holds a platform that moves back and forth along a predetermined path.

### Variables 
* int xSpeed - how fast the platform is moving horizontally
* int ySpeed - how fast the platform is moving vertically
* int maxX - the farthest right the platform can move
* int maxY - the farthest up the platform can move
* int minX - the farthest left the platform can move
* int minY - the farthest down the platform can move

# Collectible
This class is an abstract class for items the player can collect.

### Methods
* void Collected() - removes the item from the world

# Coin
This is a collectible which adds to the player's score.

### Variables 
* int amount - the point value of the coin

# Item
This is a collectible which allows the player to do something unique.