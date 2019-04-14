# Rules
### Win Condition
The player must either defeat the boss and the end of each facility or reach the end of the level. The end of each level is indicated by an elevator platform or a well lit area which the camera stops moving towards (forcing the player to walk off the right side of the screen to provide a sense of completion). The player doesn't need to have any parts other than their head to win.<br>

### Loss Condition
The player loses if they fall down through the bottom of the screen off of a ledge, get hit by a projectile, or come in contact with an environmental hazard such as sawblades.
(At a later stage of development, we can have environmental hazards and projectiles just knock pieces off of the player, but this could cause issues for puzzles later on, where the player may have to backtrack for that piece to proceed, especially if it falls off of a ledge).<br>

### Other Rules
* The player controls the robot's head, and any parts attached to it. This means that the camera will follow the head, and once they detach from a piece, it will become inanimate.<br>
* In the first level, the player starts with just a head, but in every level afterwards, they keep their part loadout from the previous level. (Alternatively, they always start as just a head, or we provide them with a custom loadout). <br>
* Every level will contain all of the parts the player needs to win <br>
* The player will only be able to have one of each part equipped (one head, one pair of arms, and one pair of legs). If they come into contact with a new part, it swaps with the old one they had equipped (if any).<br>
* The number of parts you have increases your overall character height, limiting the areas you can fit into.<br>

# Player Mechanics
### Basic Controls and Movement
* You control character movement using "A" to move left, "D" to move right and "W" to jump.<br>
* Press "Spacebar" to detach a part and jump.<br>
* You only have 1 jump typically, which is consumed by jumping or detaching parts, after using all of your jumps, they only replenish once you land on the ground again.<br>
* Some limbs have active abilities. Arm abilities are aimed using the cursor's position in respect to the player character, and can be activated using the "Left Mouse Button". Leg abilities are mostly passive, but some are activated using the "Right Mouse Button".<br>

### Head
As just a head, your character rolls around, gathering speed up to a certain limit. You are the smallest form you can be, allowing you to traverse tight spaces. You can jump 1/5 the height of what you could with legs, but you can roll up ramps and launch yourself into the air that way. When connecting with other pieces, the head has the lowest position-snap priority (that is, it will always snap above the position of any arms or legs it comes in contact with, rather than the legs or arms snapping to the head). You cannot replace your head in the game, but potentially later in development, we can add modifications.

**Scaler Augment**<br>
Your head is capable of adhering to and rolling along any surface whilst not attached to any other limbs. You can jump once from a surface you have adhered to.

**Spear Augment**<br>
Instead of jumping, you can now press and hold "W" to expand spikes from your head, increasing the radius of your outer hitbox. This outer hitbox managed collisions but doesn't damage you, the only way to take damage is to have the central hitbox (the size of your head) take damage. This holds your central (primary) hitbox above the ground and allows you to traverse spikey floor.<br>

### Arms
With just arms and a head, your character can now jump 2/5 the height of what you could with legs, but you are shorter than if you also had legs. Most arms allow you to pick up and carry a box by standing next to it and pressing the "Left Mouse Button", pressing it once more to drop it. Most arms also allow you to climb on surfaces with handholds, including both walls and ceilings. When equipped with arms that have an active ability, and whilst away from a box, you can aim using the cursor relative to the character controller, and use that ability by pressing the "Left Mouse Button". When connecting with other pieces, the arms have the second highest position-snap priority (that is, it will always snap above the position of any legs it comes in contact with).

**Artillery**<br>
Clicking and holding the left click button causes the arms to fold up over your head, and your legs to lock in place. You can then aim your arms (which have combined to become an artillery barrel containing your head). The barrel will angle towards your mouse, and a dotted line detailing the path of motion (accounting for the arc caused by gravity) of the head when it is fired will show (slowly fading with distance). If another key is pressed, the form will revert back to normal, otherwise, clicking the mouse button again will fire your head along the prescribed path, effectively detaching the legs and arms from the player controller.<br>

**Basic**<br>
These arms have no special ability, they can only be used to pick things up and hold on to surfaces with handholds.<br>

**Cannon**<br>
Allows you to charge and fire projectiles by pointing with the cursor, and holding and releasing the "Left Mouse Button", with a short distance aiming indicator. Projectiles are unaffected by gravity and can be used to temporarily activate buttons, or kill enemies.<br>

**Grappling**<br>
Fire a grappling hook towards the cursor position by pressing the "Left Mouse Button". If you hit a designated anchor point, the grapple will remain attached, allowing you to swing across gaps. If you are on the ground and have fired the grapple successfully at an anchor point, you will not be pulled towards it, you must either jump off of the edge of your platform to swing. Alternatively, whilst on the ground, and connected to a grappling point, you can press the "Spacebar" button to disconnect your arms and legs (instead of just legs) and then roll along the rope as a head (which becomes a solid platform, connecting the arms and the anchor point.<br>

**Shield**<br>
Allows you to create a circular forcefield upon pressing and holding the "Left Mouse Button", around you for a short time. While the shield is active, it absorbs enemy laser fire and then directs it towards the cursor (both absorbing and emitting from the edge of the forcefield).<br>

### Legs
With legs, you gain access to the character's full jumping potential but also become taller, limiting the spaces that you can fit into. When connecting with other pieces, the legs have the highest position-snap priority (that is, every other part will snap above the position of the legs). Most legs have passive abilities, but those with active powers can be controlled using the "Right Mouse Button".<br>

**Afterburners**<br>
While these legs are equipped, your jump capacity increases to 2, allowing you to jump once more while in the air.<br>

**Basic**<br>
These legs have no special ability.<br>

**Groundbreakers**<br>
If you have fallen further than your max jump height, these legs automatically combine to form a spinning drill bit that can destroy damaged floor blocks. This makes destroying such blocks a challenge of getting up to a vantage point and making sure there is a clear path from which to leap downwards. Once the drill is activated, you pass through and destroy damaged floor as though it wasn't there. Upon landing on any non-damaged floor, the legs spin back out from their combined drill form.<br>

**Powersliders**<br>
While the player is moving sideways, they can press the "Right Mouse Button" to slide along the ground, allowing them to pass through narrow spaces. The duration of the slide will be for as long as the player holds down the button, or until the player falls off of a ledge, or comes in contact with an enemy or wall.<br>

**Vaulter's Greaves**<br>
Frog-like legs that allow the player to jump much higher than they would usually be able to. Holding down and releasing the jump button will cause the player to crouch and then do an even larger jump on the release of the jump button.
<br>
Potentially, the player also bounces whenever they hit the ground, with some horizontal randomness applied to the jump, giving them a sense of powerful motion but unsteady control (like a pogo stick). If this is the case, the player would only be able to jump higher by timing their jump within a very short period of them hitting the ground.<br>