**Format:** Comma-delimited  
Extension .lv for level files, .save for save states (both will really just be text files)

Start with **time left**  
Level size - **width,height**  
Screen bounds - **x,y** - coordinate with respect to the level at which the viewing area should start

Then list of objects in the level in these formats (based on object):

_**Player:**_ **"player",x,y,width,height,xSpeed,ySpeed,item,health** (item and health for later versions)  
_**Platform:**_ **"platform",x,y,width,height**  
_**Collectible:**_ **"collectible",kind of collectible,x,y,width,height,value**  

x's and y's should be relative to the beginning of the level.

### Example:

`500`  
`1000,300`  
`0,0`  
`player,10,80,25,48,0,0,none,4`  
`platform,120,350,100,50`  
`platform,120,350,100,50`  
`platform,120,350,100,50`  
`platform,120,350,100,50`  
`collectible,coin,10,80,32,32,10`  
`collectible,coin,20,80,32,32,10`  
`collectible,coin,30,80,32,32,10`  
`collectible,coin,10,10,32,32,10`  
`collectible,coin,10,50,32,32,50`  
`collectible,coin,300,60,32,32,10`  