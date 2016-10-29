**Format:** Comma-delimited  
Extension .lv for level files, .save for save states (both will really just be text files)

Start with **time left**  
Level size - **width,height**  
Screen bounds - **x,y** - coordinate with respect to the level at which the viewing area should start

Then list of objects in the level in these formats (based on object):

_**Player:**_ **"player",x,y,width,height,xSpeed,ySpeed,item,health** (item and health for later versions)  
_**Platform:**_ **"platform",x,y,width,height,image,xSpeed,ySpeed,xRange,yRange** - image is filename of platform texture (xSpeed, ySpeed, xRange, and yRange are used for moving platforms)
_**Collectible:**_ **"collectible",x,y,width,height,image,kind of collectible,value** - can leave image blank (place an underscore as placeholder) since image is determined inside program
_**Coin:**_**"coin",x,y,width,height,amount** - amount is the point value of collecting it
_**Enemy:**_**"enemy",x,y,width,height,image,xSpeed,ySpeed**
_**Finish:**_**"finish",x,y,width,height**


x's and y's should be relative to the beginning of the level.

**See one of the .lv files for an example**