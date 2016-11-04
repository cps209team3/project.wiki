**Format:** Comma-delimited  
Extension .lv for level files, .save for save states (both will really just be text files)

Start with time - **totalTime,timeLeft**  
Level size - **width,height**  
Screen bounds - **x,y** - coordinate with respect to the level at which the viewing area should start

Then list of objects in the level in these formats (based on object):

_**Player:**_ **"player",x,y,width,height,image,startX,startY,xSpeed,ySpeed,item,health** (item and health for later versions)  
_**Platform:**_ **"platform",x,y,width,height,image,xSpeed,ySpeed,xRange,yRange** - image is filename of platform texture (xSpeed, ySpeed, xRange, and yRange are used for moving platforms)
_**Coin:**_**"coin",x,y,width,height,image** - amount is the point value of collecting it
_**Collectible**_**"collectible",x,y,width,height,image,type** - type controls whether collectible is a jump,speed,shield, or score power-up.  
_**Enemy:**_**"enemy",x,y,width,height,image** - the speed and damage are constant
_**FlyingEnemy:**_**"flyingenemy",x,y,width,height,image** - the vertical/horizontal speed and damage are constant  
_**End of level:**_**"endGame",x,y,width,height,image**


x's and y's should be relative to the beginning of the level.

**See one of the .lv files for an example**