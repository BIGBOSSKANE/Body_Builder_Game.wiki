# Enemy Mechanics
### Basic Enemies
These enemies will show up regularly in levels, and will not only provide players with challenges in their journey but tools with which they can overcome other obstacles. When destroyed, they break up into parts and fall onto the floor as debris.<br>

**Banshee**<br>
These mounted and immobile laser turrets always aim towards the player with a red laser (that fades over a few centimetres of screen space). When the player is within their line of sight (there is no terrain, enemies or objects between them), they will charge up a shot over 1.5 seconds and fire a powerful beam for 3 seconds.

Whilst firing the laser beam, it will immediately stop following the player and remain locked at the same angle as when it started firing. This laser kills the player, but can also be used to power up energy cells, destroy other enemies, or destroy debris and damaged floors. The reason that the laser lasts this long, is so that the player cannot jump over it to dodge, it, and so that they can later use the [Shield Arms](https://github.com/BIGBOSSKANE/Body_Builder_Game/wiki/Player-Arms) to redirect the laser towards the elements listed above.

The laser does not destroy the player immediately though, instead, it causes them to freeze, with a lightning effect surging over them for 1.5 seconds, and then they explode and die. The reasoning for this effect is so that the player can use the Tether arms to create a pseudo power cord from the torso to a power cell (the player will be able to bait a banshee laser while connected to a power cell, then detach their head at the last second, sacrificing their body to charge the cell).

If the player leaves the line of sight during this charge up duration, the turret will wind down over 1 second. Whilst winding down, if the player re-enters the turret's line of sight, it will start at the previous level of charge it had. This help maintain a sense of threat, and also prevent issues like falling debris safe the player by fully resetting the banshee's charge.

The banshee's charge up phase is made threatening by a metallic screech and rising rushing sound, as its front opens like teeth and the laser weapon extrudes outwards. When it fires the laser, the sound effect will be tied in with a heavily distorted scream.

_**STRETCH GOAL**_
We could potentially add mirror level mechanic later, where the laser can reflect off of elements of the environment, so the player needs to note which directions the laser will come at them from, or potentially move elements of the environment to set up a path for the laser to reach a power cell.

<rb>

**Defence Drone**<br>
These hovering drones patrol back and forwards along a scripted path. They have a yellow scanning cone in front of them, and if the player enters it, the drone will give chase and begin firing rapidly at the player.<rb>

**Porterbot**<br>
These small helicopter drones move around the level carrying boxes, along scripted, looping paths. Jumping on them from above will kill the player as they hit the helicopter blades. Shooting it will destroy it and cause it to drop its cargo. Larger porterbots will carry platforms suspended by ropes, allowing the player to jump on board and take a ride.<rb>

**Gyre (Cleaning Beyblade)**<br>
These spinning top robots are low to the ground, have sawblade edges which will damage the player, and a flat top which, when jumped on, gives the player a large upwards boost. These robots move on a looping path along a flat surface, stopping at ledges or walls to move in the opposite direction. If two collide with each other, one will jump on the head of the other, stacking to become a column that can keep building upwards (with the larger stack jumping on top of the smaller stack each time). Large columns like this allow the player to create much higher jumping platforms and allow them to reach new heights.<br>
These robots are stationed throughout the districts as cleaners, and are deployed from cleaning modules throughout the level. If debris falls near a cleaning module, it will begin to deploy Gyres continuously. If debris falls near a Gyre, it will change its course to move towards the debris. The player can kill a Gyre by shooting its top with the Cannon arms or jumping on them with Groundbreaker legs.<br>
Visual Design: Rounded edge rectangle for the top part, with an extruded (vertically symmetrical) trapezium on top which acts as the jump boost. We can also have a police siren on top that activates if it sees the player or debris on the ground.  The bottom should be a circle on another layer, and the top should tilt over it as it is moving, as it leans into the motion. Spinning blades will be in the centre of the upper body, extruding outwards.
<rb>

___

### Minibosses
These enemies are not as common, and often have an area of the level custom-built for them. The player must defeat a miniboss before they can proceed.<br>

**Artillery**<br>
This robot is like a Banshee with spider legs, that can move along the ground to follow the player whilst aiming a laser at them. It will also fire three missiles into the air every ten seconds, which will then strike three separately telegraphed areas directly downwards from the top of the screen. Each shot will kill the player instantly. The only way to kill an artillery is to platform above it to dodge the laser while avoiding the missiles, and then use Cannon arms or Groundbreaker legs to hit it whilst the laser is on cooldown.<rb>

**Deadzone**<br>
A floating spherical drone that projects a field of lightning around it. If the player is in the field for 1 second, they are destroyed. The drone also projects a visible secondary ring, which indicates its follow range (in which the player will be chased). It will be able to move through walls and will use a dynamic controller with no gravity. Its movement should imply that it has a high amount of mass, so it takes a while to get up to speed, and can overshoot if the player dodges around it, giving them a chance.<rb>

___

### Bosses
One of each of these powerful enemies resides in each district of the overworld. They may appear from time to time throughout the levels in their district but will be unkillable, until the final confrontation at the end of the district's final level, in which the player must destroy the boss to complete the district.<br>

**Lift**<br>
This robot is in control of the underground facility that the player begins in. Throughout the arena it is in, there are several tracks built into the walls. The Lift can only travel along these and has three cannons on it that fire at the player. The lift can only rotate 90 degrees on certain intersections that have a spinner. The player must chase the lift and stay on the side without a cannon, to do as much damage as possible without the risk of getting hit. The lift will move further throughout the level when it takes enough damage to reach its threshold.<br>

**Train**<br>
This boss is in control of the transport district. The fight will take place on the back of the train, which is built like a level, with its own obstacles and enemies. At the end of every few carriages, an energy cell can be powered up to detach the previous carriages. The last few carriages have no enemies but do have obstacles that the train is travelling past, that the player must dodge. On the final carriage, <br>

**Blade**<br>
In control of the sawmill district. This bossfight occurs in an encolsed room, with walls that have a variety of vertical, horizontal and diagonal walls at irregular intervals. It will float in the middle of the arena, and then fly towards the player. If the player dodges it, it will then continually bounce off of the walls it collides with for 15 seconds, getting faster over time, and then eventually embed itself in a wall, allowing the player to shoot at it and damage it. This will occur 3 times before the player can finally destroy it. If the blade collides with a player, it kills them instantly.<br>

**Walking Fortress**<br>
This enormous robot contains a small level itself. The player will have to avoid its attacks in an outdoor environment, and then get close enough to use the grapple to climb on board. There the player will have to deal with obstacles and enemies while trying to overload 3 energy cells and shut down the Fortress. There will be several areas that the player needs to get through that are open to the outside. If they take too long in these areas, the Walking Fortress will start firing at you from outside.