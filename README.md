# in-class-activities
## Devlogs
### W1
When camera was moved off of the Cat gameObject, the camera no longer moved in conjunction with the cat.
https://sour-ch1p.itch.io/in-class-activity-1

### W2
Why are the r, g, and b variables floats instead of ints, bools, or strings?
The values can only exist from 0 to 1, so to create a gradual shift in the colors, we use decimals. Also its not text, nor is it a true or false value.
Why is the _bounce variable an int instead of a float, bool, or string?
The ball cannot .5 bounce or .3 bounce so we keep it a whole number using int.
The error you got after Step 4 of Part 2 told you something useful about why that line of code was broken- what was it?
A semi colon was needed at the end of the line.

### W3
1.
Ouput/return type -> string. Input/parameters -> float and a boolean.

Ouput-> void. Input-> float.

Output-> boolean. Input-> float.

2. The metaphor my group chose was a component is like a game character, a class is like a spell, and the methods are attributes of the spell, and the variables are the statis effects.

3. I believe the speeed multiplier is affecting the color.

### W4
<img width="1152" height="648" alt="OnCollisionStay" src="https://github.com/user-attachments/assets/13853263-9859-4b63-aa9f-5f4616d6da14" />

### W6

Deer Class

1. The class will need member variables for the movement speed, turn speed, bool for if the deer is walking

2. The methods needed will include Start() and Update() and a collision method

3. The collision method should return a bool to see if the deer is colliding with the intended object. The update should be calling the collision method. The start method should start the movement. Not exactly sure how to stop the deer, but hopefully I’ll figure that out.

(after completing the assignment I was very wrong about my plan)

### W7
1. What member variables does this class need?

a serialized speed variable, an array of bat game objects, boolean to determine if the bat is chasing the player

2. What methods does this class need? Should it be something that Unity provides (like Start(), Update(), or a collision method), or one you write?

Update(), Chase(), Enable(), Disable(), SetDestination, GetComponent<>()

3. What should the method(s) do?

Enable and disable will be used to start and stop the chase. SetDestination wll be used to make the bats move towards the player.

### W8

What was wrong with the code in step 2? 

The code was using transform.postition which changes the position of the object in the world. Whereas when I changed it to transform.Translate(), that moves the object in relation to itself.

### W9

- When working on the final today in class, I started creating a tile pallete. 
- I was reviewing the notes from Week 6 to create a tile map. 
- I am still confused how to make a sprite sheet out of the tile map, but I'll watch a youtube video tonight.

### W10

- FIxed the checkbox UI to actually display
- Required items also disply now
- I was working on making sure that the items that are kicked get marked off under the hood and also within the UI (not done with that yet though)
<img width="1151" height="636" alt="Screenshot 2026-11-30 200448" src="https://github.com/user-attachments/assets/0516b25c-008c-4120-a2da-c554b3b3bc8e" />


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
