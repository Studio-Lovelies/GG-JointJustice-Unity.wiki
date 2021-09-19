### FADE_OUT

Waits for completion

Values: number of seconds for the fade out to take. Decimal numbers allowed

Fades the screen to black, only works if not faded out.

### FADE_IN

Waits for completion

Values: number of seconds for the fade in to take. Decimal numbers allowed

Fades the screen in from black, only works if faded out.


### CAMERA_PAN

Continues right after starting.

Values: Number of seconds for the fade in to take, and an x and y position to pan to. 0,0 is the default position.

Pans the camera over a given amount of time to a given position in a straight line. Continues story after starting. Use WAIT to add waiting for completion. 

### CAMERA_SET

Instant

Values: x and y position to set to. 0,0 is the default position.

Sets the camera to a given position.

### SHAKESCREEN

Waits for completion

Value: Decimal number representing the intensity of the screen shake.

Shakes the screen.

### SCENE

Instant

Values: [Background scene](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#background-scenes)

Sets the scene. If an actor was already attached to target scene, it will show up as well.

### SHOW_ITEM

Instant

Values: [Evidence](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#background-scenes) and a position on the screen (Left, Right, Middle)

Shows the given evidence on the screen in the given position.