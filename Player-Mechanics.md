# Player Mechanics
### Basic Controls and Movement
* You control character movement using "A" to move left, "D" to move right and "W" to jump.<br>
* Press "Spacebar" to detach a part and jump.<br>
* You only have 1 jump typically, which is consumed by jumping or detaching parts, after using all of your jumps, they only replenish once you land on the ground again.<br>
* Some limbs have active abilities. Arm abilities are aimed using the cursor's position in respect to the player character, and can be activated using the "Left Mouse Button". Leg abilities are mostly passive, but some are activated using the "Right Mouse Button".<br>
* You gain additional height while you have legs and/or arms equipped, limiting your ability to enter low areas. To keep this consistent, the dimensions of each part (head, arms and legs) should remain the same regardless of special abilities.<br>

### Camera Movement
The camera will be centred on the player character, with the height and outward zoom increased as the player accrues more parts. When the player reaches the edge of the level, the camera should lock in place, so that the area the player can interact with stays onscreen rather than the bare walls surrounding the game.<br>
Whenever the player enters a new puzzle that spans a large area, it may be worth locking the player controller in place, and then zooming the character controller out and panning it through the level to provide a tour of its important elements.
<br>

#### Screen Size
The screen size should scale slightly based on the number of components the player has, making them feel as though their height has increased their vision, and their ability to access more of the map. When the player is just a head, the screen size should be the height of 7 full body characters, just a head and one other component, 8 full body characters, and complete, 9 full body characters. Scaling will occur over 1 second, and start 0.5 seconds after the player has gained or lost a component.

When the character is on an elevator or reformation (checkpoint) platform, they can scroll down to move the camera outwards to expand the screen to up to double its size, allowing them to see the puzzle and its elements. Moving off of the platform, will cause the screen to zoom back in over a 2 second period after a 0.5 second delay. Preventing zooming out while in the middle of the level is intentional, as the aim is to make the player feel more immersed and reactionary, while scrolling initially allows them to orient themselves or strategize (which makes the game slightly less exciting but a bit easier). This allows the player to choose their own pace of approach.
___

### Head
As just a head, your character rolls around, gathering speed up to a certain limit. You are the smallest form you can be, allowing you to traverse tight spaces. You can jump 1/5 the height of what you could with legs, but you can roll up ramps and launch yourself into the air that way. When connecting with other pieces, the head has the lowest position-snap priority (that is, it will always snap above the position of any arms or legs it comes in contact with, rather than the legs or arms snapping to the head). You cannot replace your head in the game, but potentially later in development, we can add modifications.

**Scaler Augment**<br>
Your head is capable of adhering to and rolling along any surface whilst not attached to any other limbs. You can jump once from a surface you have adhered to.

**Pincushion Augment**<br>
Instead of jumping, you can now press and hold "W" to expand spikes from your head, increasing the radius of your outer hitbox. This outer hitbox managed collisions but doesn't damage you, the only way to take damage is to have the central hitbox (the size of your head) take damage. This holds your central (primary) hitbox above the ground and allows you to traverse spikey floor.<br>

___

### Arms
With just arms and a head, your character can now jump 2/5 the height of what you could with legs, but you are shorter and slightly slower than if you also had legs. Without legs, the base of your torso elevates slightly into your chest, and a ball bearing wheel pops out of the base of the abdomen (there is no overall height change to the character. Rather than the initial idea of using the arms as pseudo-legs, the ball bearing allows them to retain all functionality without legs. Arm movement will be the same as when running, but slightly slower.

Most arms allow you to pick up and carry a box by standing next to it and pressing the "Left Mouse Button", pressing it once more to drop it. Most arms also allow you to climb on surfaces with handholds, including both walls and ceilings. When equipped with arms that have an active ability, and whilst away from a box, you can aim using the cursor relative to the character controller, and use that ability by pressing the "Left Mouse Button". When connecting with other pieces, the arms have the second highest position-snap priority (that is, it will always snap above the position of any legs it comes in contact with).

**Artillery**<br>
Clicking and holding the left click button causes the arms to fold up over your head, and your legs to lock in place. You can then aim your arms (which have combined to become an artillery barrel containing your head). The barrel will angle towards your mouse, and a dotted line detailing the path of motion (accounting for the arc caused by gravity) of the head when it is fired will show (slowly fading with distance). If another key is pressed, the form will revert back to normal, otherwise, clicking the mouse button again will fire your head along the prescribed path, effectively detaching the legs and arms from the player controller.<br>

**Basic**<br>
These arms have no special ability, they can only be used to pick things up and hold on to surfaces with handholds.<br>

**Lifter**<br>
Able to hold up doors or pick up heavy cubes (indicated by orange colour and heavy symbol), or punch through damaged walls.<br>

**Cannon**<br>
Allows you to charge and fire projectiles by pointing with the cursor, and holding and releasing the "Left Mouse Button", with a short distance aiming indicator. Projectiles are unaffected by gravity and can be used to temporarily activate buttons, or kill enemies.<br>

**Tether**<br>
Fire a grappling hook towards the cursor position by pressing the "Left Mouse Button". If you hit a designated anchor point, the grapple will remain attached, allowing you to swing across gaps. If you are on the ground and have fired the grapple successfully at an anchor point, you will not be pulled towards it, you must either jump off of the edge of your platform to swing. Alternatively, whilst on the ground, and connected to a grappling point, you can press the "Spacebar" button to disconnect your arms and legs (instead of just legs) and then roll along the rope as a head (which becomes a solid platform, connecting the arms and the anchor point.
While tethered, you also act as a lightning conductor to the target, so you can detach and use your body as a sacrifice to charge a power cell.
<br>

**Shield**<br>
Allows you to create a circular forcefield upon pressing and holding the "Left Mouse Button", around you for a short time. While the shield is active, it absorbs enemy laser fire and then directs it towards the cursor (both absorbing and emitting from the edge of the forcefield).<br>

___

### Legs
With legs, you gain access to the character's full jumping potential but also become taller, limiting the spaces that you can fit into. When connecting with other pieces, the legs have the highest position-snap priority (that is, every other part will snap above the position of the legs). Most legs have passive abilities, but those with active powers can be controlled using the "Right Mouse Button".<br>

**Afterburners**<br>
While these legs are equipped, your jump capacity increases to 2, allowing you to jump once more while in the air.<br>

**Basic**<br>
These legs have no special ability.<br>

**Groundbreakers**<br>
If you have fallen further than your max jump height, these legs automatically combine to form a spinning drill bit that can destroy damaged floor blocks. This makes destroying such blocks a challenge of getting up to a vantage point and making sure there is a clear path from which to leap downwards. Once the drill is activated, you pass through and destroy damaged floor as though it wasn't there. Upon landing on any non-damaged floor, the legs spin back out from their combined drill form.<br>

**Sea Legs**<br>
These legs combine in water to create a propeller, that effectively allows you to effectively fly underwater. While in water, you have a much faster movement speed than on the ground, and you can move directly upwards, breaching the surface of the water to perform a jump much larger than you would usually be able to.<br>

**Powersliders**<br>
While the player is moving sideways, they can press the "Right Mouse Button" to slide along the ground, allowing them to pass through narrow spaces. The duration of the slide will be for as long as the player holds down the button, or until the player falls off of a ledge, or comes in contact with an enemy or wall.<br>

**Vaulter's Greaves**<br>
Frog-like legs that allow the player to jump much higher than they would usually be able to. Holding down and releasing the jump button will cause the player to crouch and then do an even larger jump on the release of the jump button.
<br>
Potentially, the player also bounces whenever they hit the ground, with some horizontal randomness applied to the jump, giving them a sense of powerful motion but unsteady control (like a pogo stick). If this is the case, the player would only be able to jump higher by timing their jump within a very short period of them hitting the ground.<br>