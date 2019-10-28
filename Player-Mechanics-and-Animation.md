# Player Mechanics and Animation
### Basic Controls and Movement
* You control character movement using "A" to move left, "D" to move right and "W" to jump.<br>
* Press "Spacebar" to detach a part and jump.<br>
* You only have 1 jump typically, which is consumed by jumping or detaching parts, after using all of your jumps, they only replenish once you land on the ground again.<br>
* Some limbs have active abilities. Arm abilities are aimed using the cursor's position in respect to the player character, and can be activated using the "Left Mouse Button". Leg abilities are mostly passive, but some are activated using the "Right Mouse Button".<br>
* You gain additional height while you have legs and/or arms equipped, limiting your ability to enter low areas. To keep this consistent, the dimensions of each part (head, arms and legs) should remain the same regardless of special abilities.<br>

#### Basic Animations Required
**Idle**
* _Just a Head_ - Blinking, looking around with eyes (will look at cursor if there is mouse activity), Antenna Twitch.<br>
* _Head and Arms_ - Blinking, looking around with eyes and neck tilt (will look at cursor if there is mouse activity), Slight bob up and down as if breathing.<br>
* _Head and Legs_ - Blinking, looking around with eyes and head rotate (will look at cursor if there is mouse activity), some occasional shifting of weight between feet (potentially a separate animation).<br>
* _Full Body_ - Blinking, looking around with eyes and neck tilt (will look at cursor if there is mouse activity), slight bob up and down in shoulders as if breathing, some occasional shifting of weight between feet (potentially a separate animation).<br>

**Move**
* _Just a Head_ - This will be done through programming, the head will rotate as a dynamic rolling object.<br>
* _Head and Arms_ - Spinning Roller, running arms, forwards lean (slight), head bob with shoulder movement, slightly narrowed eyes.<br>
* _Head and Legs_ - Running Legs, head bouncing (potentially), slightly narrowed eyes.<br>
* _Full Body_ - Running Arms, running Legs, forwards lean (slight), head bob with shoulder movement, slightly narrowed eyes.<br>

**Move into Idle**
* _Just a Head_ - This will be done through programming, have the eyes, black face screen, and head case on different layers (as different objects). Have the eyes continue to spin in a circular motion for a bit after the head stops moving.<br>
* _Head and Arms_ - Twist to slow down, roller spins backwards, tilts and rights self.<br>
* _Head and Legs_ - Skid to a stop, head wobble.<br>
* _Full Body_ - Skid to a stop, arm twist, head tilts and rights itself.<br>

**Jump from Standstill**
* _Just a Head_ - This will be done through programming. The player head will quickly expand and retract as though the plates are pulsing outwards to force it to briefly jump.<br>
* _Head and Arms_ - The arms will wind backwards, and swing/pump forwards, inwards and upwards (like swinging your arms for a jump wind-up). Characters chest and balljoint will compress, then expand.<br>
* _Head and Legs_ - Legs crouch and spring. Potentially later have another animation for the head lagging behind as the character body starts to fall.<br>
* _Full Body_ - Arm wind up, leg crouch and spring.<br>

**Moving Jump**
* _Just a Head_ - Same as idle.<br>
* _Head and Arms_ - Same as idle, but with forwards lean, then angle backwards to even out.<br>
* _Head and Legs_ - Legs skid/brace and jump.<br>
* _Full Body_ - Upper body has a forwards lean, angling backwards to even out, while the legs skid/brace and jump.<br>
<br>

### Camera Movement
The camera will be centred on the player character, with the height and outward zoom increased as the player accrues more parts. When the player reaches the edge of the level, the camera should lock in place, so that the area the player can interact with stays onscreen rather than the bare walls surrounding the game.<br>
Whenever the player enters a new puzzle that spans a large area, it may be worth locking the player controller in place, and then zooming the character controller out and panning it through the level to provide a tour of its important elements.
<br>

#### Screen Size
The screen size should scale slightly based on the number of components the player has, making them feel as though their height has increased their vision, and their ability to access more of the map. When the player is just a head, the screen size should be the height of 7 full body characters, just a head and one other component, 8 full body characters, and complete, 9 full body characters. Scaling will occur over 1 second, and start 0.5 seconds after the player has gained or lost a component.

When the character is on an elevator or reformation (checkpoint) platform, they can scroll down to move the camera outwards to expand the screen to up to double its size, allowing them to see the puzzle and its elements. Moving off of the platform, will cause the screen to zoom back in over a 2 second period after a 0.5 second delay. Preventing zooming out while in the middle of the level is intentional, as the aim is to make the player feel more immersed and reactionary, while scrolling initially allows them to orient themselves or strategize (which makes the game slightly less exciting but a bit easier). This allows the player to choose their own pace of approach.
___

### Head
As just a head, your character rolls around, gathering speed up to a certain limit. You are the smallest form you can be, allowing you to traverse tight spaces. You can jump 1/5 the height of what you could with legs, but you can roll up ramps and launch yourself into the air that way. When connecting with other pieces, the head has the lowest position-snap priority (that is, it will always snap above the position of any arms or legs it comes in contact with, rather than the legs or arms snapping to the head). You cannot replace your head in the game, but potentially later in development, we can add the following modifications. If the level demands it, the player will receive a head augment automatically when crossing over a checkpoint, or entering the level for the first time. The augment will remain until the checkpoint or elevator after it is last needed.

**Scaler Augment**<br>
Your head is capable of adhering to and rolling along any surface whilst not attached to any other limbs. You can jump once from a surface you have adhered to.

**Pincushion Augment** - Scrapped Feature<br>
Instead of jumping, you can now press and hold "W" to expand spikes from your head, increasing the radius of your outer hitbox. This outer hitbox managed collisions but doesn't damage you, the only way to take damage is to have the central hitbox (the size of your head) take damage. This holds your central (primary) hitbox above the ground and allows you to traverse spikey floor.<br>

___

### Arms
With just arms and a head, your character can now jump 2/5 the height of what you could with legs, but you are shorter and slightly slower than if you also had legs. Without legs, the base of your torso elevates slightly into your chest, and a ball bearing wheel pops out of the base of the abdomen (there is no overall height change to the character. Rather than the initial idea of using the arms as pseudo-legs, the ball bearing allows them to retain all functionality without legs. Arm movement will be the same as when running, but slightly slower.

Most arms allow you to pick up and carry a box by standing next to it and pressing the "Left Mouse Button", pressing it once more to drop it. Most arms also allow you to climb on surfaces with handholds, including both walls and ceilings. When equipped with arms that have an active ability, and whilst away from a box, you can aim using the cursor relative to the character controller, and use that ability by pressing the "Left Mouse Button". When connecting with other pieces, the arms have the second highest position-snap priority (that is, it will always snap above the position of any legs it comes in contact with).

[Specialised Arm Components](https://github.com/BIGBOSSKANE/Body_Builder_Game/wiki/Player-Arms)

___

### Legs
With Legs, you gain access to the character's full jumping potential but also become taller, limiting the spaces that you can fit into. When connecting with other pieces, the legs have the highest position-snap priority (that is, every other part will snap above the position of the legs). Most legs have passive abilities, but those with active powers can be controlled using the "Right Mouse Button".<br>

[Specialised Leg Components](https://github.com/BIGBOSSKANE/Body_Builder_Game/wiki/Player-Legs)