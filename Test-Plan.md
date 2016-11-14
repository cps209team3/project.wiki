### Test 1
1.	Start a level with platforms you can collide with on all sides.
2.	When you start, you should be standing on a platform a therefore colliding with it on top. **The player should not fall through.**
3.	Collide with a platform from the left while on the ground. **The player should be stopped by the platform.**
4.	Collide with a platform from the right while on the ground. **The player should again be stopped by the platform.**
5.	Jump and collide with a platform from below. **The player should stop rising and start falling when he touches the platform.**
6.	Collide with a platform from the left while in midair. **The player should be stopped by the platform and fall.**
7.	Collide with a platform from the right while in midair. **The player should again be stopped by the platform and fall.**

### Test 2
1.	Start a level with at least one of both types of enemies.
2.	Collide with a ground enemy from the left. **The player should recoil and lose a life.**
3.	Collide with a ground enemy from the right. **The player should again recoil and lose a life.**
4.	Collide with a ground enemy from above (i.e. jump on it). **The player should bounce off, gain 15pts., and the enemy should be defeated.**
5.	Collide with a ground enemy while kicking. **The player should gain 15pts. and the enemy should be defeated.**
6.	Collide with a flying enemy from the left. **The player should recoil and lose a life.**
7.	Collide with a flying enemy from the right. **The player should again recoil and lose a life.**
8.	Collide with a flying enemy from above. **The player should bounce off, gain 15pts., and the enemy should be defeated.**
9.	Collide with a flying enemy from below. **The player should stop rising and start falling, receive 15pts., and the enemy should be defeated.**
10.	Collide with a flying enemy while kicking. **The player should gain 15pts. and the enemy should be defeated.**

### Test 3
1.	Start a level with powerups (you may need to play different levels in order to test them all).
2.	Obtain a score powerup and collect at least one coin and defeat at least one enemy. **The score should increment 100pts. for the coin and 30pts. for the enemy.**
3.	Clear the level with the score powerup equipped. **The score should not increment double for the time bonus.**
4.	Obtain a shield powerup and collide with an enemy from the left and right. **In both cases, the player should recoil, but not lose a life.**
5.	Obtain a speed powerup and move around with it equipped and compare to movement when it wears off. **The player’s speed should be increased with the powerup in effect, but return to normal after the effect ends.**
6.	Obtain a jump powerup. **The player should be able to jump infinitely in midair while the powerup is in effect.**
7.	With at least one powerup in effect, fall or let time run out with more than one life left to be reset to the beginning. **Any powerups in effect should be cleared.**

### Test 4
1.	Start a level and play to about halfway through. Pause the game and save the current state in slot 1. Press either load or save state to see the dialog. **Slot 1 should display the current date and time, rather than “Empty.”**
2.	Write down the time, score, lives, powerups equipped, number of enemies onscreen (of each type), and number of coins onscreen. From the pause screen, restart the level. Then pause the game and load the state in slot 1. **The player should be at the same point as saved above, with the same score, time, lives, powerups, and same enemies and coins onscreen.**
3.	Return to the title screen via the pause screen or Game Over. Load the same level and repeat step 2.
4.	Close and reopen the program. Load the same level and repeat step 2.
5.	Repeat steps 1-4 with a custom, non-built-in level.

### Test 5
1.	Start a level and turn on Cheat mode from the pause screen. **The timer should be replaced with the infinity sign, the powerup window should be overlaid with “CHEAT MODE,” and the wing and shield powerups should be equipped.**
2.	Wait for the amount of time a powerup should wear off. **The powerups should not wear off.**
3.	Wait for the amount of time that was displayed on the timer (easier to test on a short time limit level). **Nothing should happen at the point that the time would normally run out.**
4.	Collide with an enemy from both the left and right side. **The enemy should be defeated simply by collision.**
5.	Fall into a pit. **The player should be able to walk on and jump off of the bottom of the screen without dying.**

## Known bugs
* If you exit a level with Cheat Mode active, the next level you start will still have Cheat Mode on. Also, the wing and shield powerups will not be displayed as equipped, though their effects still persist.