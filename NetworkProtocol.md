## Multi-user network format

###Format of messages: 

**Playername, X, Y, spriteFilename** (this data will be contained in a space delimited list) - Each message will contain the name of the player, their x and y coordinates, and the filename of the sprite currently used to display the player (relative to the resource file). If the player has died, a negative x and y coordinate will be sent to the server.