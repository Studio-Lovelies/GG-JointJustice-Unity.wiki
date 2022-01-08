

### ACTOR

Instant

Values: [Actors](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &ACTOR:Arin

Sets the current shown actor on screen to the one provided. Starts it in the normal pose.


### SHOW_ACTOR

Instant

Values: true, false

Example: &SHOW_ACTOR:true

Shows or hides the actor on the screen. Has to be re-done after switching a scene.


### SPEAK

Instant

Values: [Actors](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &SPEAK:Arin

Makes the next non-action line spoken by the provided actor. If the speaking actor matches the actor on screen, it makes their mouth move when speaking.

### NARRATE

Instant

Values (none)

Example: &NARRATE

Makes the next non-action line spoken by the narrator, no name will be displayed.


### THINK

Instant

Values: [Actors](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &THINK:Arin

Makes the next non-action line spoken by the provided actor. Doesn't make the actor's mouth.


### SET_POSE

Instant

Values: Poses defined per [actor](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &SET_POSE:Normal

Makes the currently shown actor switch to target pose. Plays any animation associated with target pose / emotion, but doesn't wait until it is finished before continuing.


### PLAY_EMOTION

Waits for completion

Values: Poses defined per [actor](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &PLAY_EMOTION:Nodding

Makes the currently shown actor perform target emotion (fancy word animation on an actor). Practically does the same as SET_POSE, but waits for the emotion to complete. Doesn't work on all poses, possible ones are flagged. 

### SET_ACTOR_POSITION

Instant

Values: Whole number representing the target sub-position of the currently active scene and an [actor](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &SET_ACTOR_POSITION:1,Arin

Sets the target sub-position of the current bg-scene to have the target actor.