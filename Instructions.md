## Object
Get to the goal flag at the end of the level without falling or bashing into enemies!

## Controls
**Move** - Left and right arrow keys  
**Jump** - Spacebar  
**Kick (attack)** - A  
**Pause game** - P

## Title Screen Navigation
When you launch the game, the title screen is displayed.

![Title screen](https://cloud.githubusercontent.com/assets/22283396/20234457/8dbd242a-a849-11e6-9c8b-3e0603d9a49e.png)

From here, you can play a level, view high scores, launch the Map Maker application, view high scores for a level, or view the help screen.

To start playing, choose one of the default levels: easy, medium, or hard. If you have a level created with the Map Maker, you can enter its name in the text field next to the "Other Map" button and play it by pushing the button. For this to work properly, exclude the .lv extension, and the file must be in the "data" folder in the program's directory. (If the folder does not exist, run the program once to create it.)

## Game Screen
Once you've started a level, you'll see a screen like this.

![Game screen](https://cloud.githubusercontent.com/assets/22283396/20234460/8dca891c-a849-11e6-9bf6-dc5b97084924.png)

In the upper left-hand corner, your time is displayed. If you do not finish the level within this time limit, you will lose a life and return to the level's beginning.

In the upper right, your score, lives, and any equipped powerups are shown. These elements are explained below. You'll usually head right or upwards to reach the goal (though creative level designers could place the goal anywhere!). Start walking that direction, jumping over gaps, avoiding or defeating enemies, and picking up coins. Enemies and collectibles are explained later in this guide. When you touch the goal flag, you've cleared the level! If your score ranked in the top 10, you'll be prompted to enter your name to be recorded.

### Life
If you fall in a pit or run out of time, you'll lose a life and return to the level's beginning with your score reset. If you touch an enemy, you'll also lose a life, but you won't lose your score or have to start over. If you lose all of your lives, it's Game Over! You will then return to the Title Screen.

### Scoring
Each coin is worth 50 points. Defeating enemies is worth 15 points. When you reach the end of the level, you'll receive a bonus 20 points for each second left on the clock.

### Collectibles (coins and powerups)
![Coin](https://github.com/cps209team3/project/blob/master/images/goldCoin/goldCoin1.png) **Coins** - Coins are usually scattered throughout a level. Picking these up adds to your score (see Scoring above).  
![Jump powerup](https://cloud.githubusercontent.com/assets/22283396/20233875/7fc0d51c-a842-11e6-8311-7f0f6d771fe4.png) **Winged Jump** - This awesome item allows you to jump in midair as much as you want while equipped. Soar over enemies or reach high ledges with this handy powerup!  
![Speed powerup](https://cloud.githubusercontent.com/assets/22283396/20233874/7fa69c74-a842-11e6-843f-4760d05bfdc1.png) **Speed Shoes** - These shoes allow you to move faster for a short time. Dash for the goal and get those remaining time points! Just be careful not to dash into an enemy or off an edge.  
![Shield powerup](https://cloud.githubusercontent.com/assets/22283396/20233873/7f8a898a-a842-11e6-8139-1c4a2e49c487.png) **Protective Shield** - Protects you from enemies. If you run into them, you'll still recoil, but the shield will preserve your life. There's still the risk of being bumped into a hole, though.  
![Score powerup](https://cloud.githubusercontent.com/assets/22283396/20233876/7fc7bda0-a842-11e6-86e3-8dd084b9d6a0.png) **Double Score** - This item temporarily doubles the points you receive from coins and defeating enemies. Try to rack up as much as possible when this is in effect!

Once picked up, powerups immediately go into effect and last 15 seconds. After that time, they'll wear off. Careful with the wings after about 12 seconds...

### Enemies
There are two types of enemies:

![Ground robot](https://github.com/cps209team3/project/blob/master/images/groundrobot.png) **Ground robot** - This guy roams around on the ground. He'll stop and turn around at the edge of a platform.  
![Flying robot](https://github.com/cps209team3/project/blob/master/images/flyingrobot.png) **Flying robot** - This bot flies left and right a set distance in an up and down pattern. They're especially annoying over a gap you have to clear.

Enemies can be defeated by jumping on top of them or colliding with them during a kick. Flying enemies, thankfully, can also be dispatched by jumping and hitting them from below. Kicks work even in midair, so if you're running through and encounter a flying enemy, you could be reckless and jump right at it, executing a kick right before contact.

## Pause Screen
When the game is paused, this screen will appear.

![Pause screen](https://cloud.githubusercontent.com/assets/22283396/20234452/8db7df4c-a849-11e6-8375-a21392317287.png)

From here, you can restart the level, view help, save or load a game state, return to the title screen, quit, or toggle cheat mode.

### Save States
With the save/load state options, you can store or restore an instance of the game just as you left it. Each level can have three states saved at a time. Just pause the game and press "Save State" to bring up the available slots.

![Save state dialog](https://cloud.githubusercontent.com/assets/22283396/20234454/8dbb19aa-a849-11e6-9c51-a0703e981b9f.png)

You can save to an Empty slot, or overwrite a previous save. Later, you can restore the state with the "Load State" button, where you'll see a similar window from which you can pick a slot to load from. After the 15th time, you finally made it to that place in the level with three lives left? You should probably save that point in case you make a horrible blunder within the next 10 steps.

### Cheat Mode
Cheat mode allows you to automatically defeat enemies, equips you with wings and a shield that never run out, stops the timer, and allows you to walk on the bottom of the screen instead of falling. You can turn it on and off from the pause screen. This is useful for testing a level, or just copping out of true gameplay to effortlessly reach the end. True gamers don't need cheat mode, though...

![Cheat mode](https://cloud.githubusercontent.com/assets/22283396/20234458/8dc23884-a849-11e6-9aa9-b106750bd8b0.png)

# Map Maker
From the Title Screen, you can launch the companion application called Map Maker. This program provides a GUI interface for creating level files.

![Map Maker](https://cloud.githubusercontent.com/assets/22283396/20234453/8dba7dc4-a849-11e6-8417-56c42ddf6060.png)

Although you may still need to hand-edit the created .lv file, this application is extremely useful for getting the basic design down quickly. On the right, a window with all the available objects is displayed, as well as fields for editing things like time and level size. To add objects, click the icon of an object so that the button appears "pushed." You can "push" multiple buttons at a time, but only one can be pushed if you try to create an object (an error window will appear otherwise). For anything but platforms, simply push the button and click "Create Object" at the bottom to add it to the world. Once it's added, you can drag it into place with the mouse.

For platforms, push the button for the type of texture you want, then set at least the width and height of the platform before clicking Create Object. If you want the platform to move, also specify x and y speed and x and y range. 1 is reasonably paced for speeds, so don't go higher than say, 3, unless you want to crank up the difficulty significantly.

> (Moving platform parameters can be hard to get perfect just from guessing inside the Map Maker. To get these objects behaving just the way you want, it's recommended that you go ahead and save the level, test it out, and tweak the numbers by hand directly in the .lv file until it's perfect.)

To delete objects, push the "Delete" button to turn on deleting, then click on the objects you want to remove. When done, click Delete again to switch back from erasing to moving objects.

When you're done designing, enter the level name and click "Save." The level will be added to the "data" folder in the program directory, and you will be able to play the level by entering the name in the "Other Map" box on the title screen.

> Note: Objects will be layered in the order you place them. So if you place an enemy, then place a decor item such as a bush, the enemy will be displayed under the bush if it moves to that area. To fix this, you'll need to watch the order in which you place objects, or rearrange the lines in the .lv file. If you choose to do the latter, the objects toward the top will be on bottom and the ones appearing last will be displayed on top of others.