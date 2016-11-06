**Format:** Comma-delimited  
Extension .lv for level files, .save for save states (both will really just be text files)

Start with **name of level** - _should be the same as the filename only without the extension_  
Time - **totalTime,timeLeft**  
Level size - **width,height**  
Screen bounds - **x,y** - coordinate with respect to the level at which the viewing area should start
**Score** - 0 for .lv files, but something else for .save files
**file path of background image** - relative to executable folder; prefix with : to reference resource file

Then list of objects in the level in these formats (based on object):

_**Player:**_ **"player", x, y, width, height, image, startX, startY, xSpeed, ySpeed, lives, jumpPowerup, jumpPowerTime, speedPowerup, speedPowerTime, shieldPowerup, shieldPowerTime, scorePowerup, scorePowerTime** - lives is an int; the powerups at the end are booleans setting if the item is equpped or not; the "PowerTimes" are how many seconds are left before the given item wears off (these booleans and times would normally be `false` and `0` in an .lv file)  
_**Platform:**_ **"platform", x, y, width, height, image, xSpeed, ySpeed, xRange, yRange, currentX, currentY** - image is filename of platform texture (xSpeed, ySpeed, xRange, and yRange are used for moving platforms)  
_**Coin:**_ **"coin", x, y, width, height, image, amount, visible** - amount is the point value of collecting it; visible is a boolean tracking if the coin's not been picked up yet (always `true` in .lv files)  
_**Collectible**_ **"collectible", x, y, width, height, image, type, visible** - type controls whether collectible is a jump, speed, shield, or score power-up; visible is a boolean tracking whether the item has not been picked up (always `true` in .lv files)  
_**Enemy:**_ **"enemy", x, y, width, height, image, visible, currentX, currentY** - the speed and damage are constant; visible is a boolean tracking whether the enemy's been defeated yet (always `true` in .lv files)  
_**FlyingEnemy:**_ **"flyingenemy", x, y, width, height, image, visible, currentX, currentY** - the vertical/horizontal speed and damage are constant    
_**End of level:**_ **"endGame", x, y, width, height, image**


x's and y's should be relative to the beginning of the level.

**See one of the .lv files for an example**