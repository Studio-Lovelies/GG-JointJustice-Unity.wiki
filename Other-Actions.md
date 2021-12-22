### WAIT

Waits for completion

Values: Time in seconds to wait

Example: &WAIT:1

Waits for x amount of time before continuing automatically

### WAIT_FOR_INPUT

Waits for completion

Values: None

Example: &WAIT_FOR_INPUT

Waits for user input before continuing.

### PLAY_SFX

Instant

Values: [SFX](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#sfx)

Example: &PLAY_SFX:evidenceShoop

Plays provided SFX

### PLAY_SONG

Instant

Values: [Song](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#song)

Example: &PLAY_SONG:turnaboutGrumpsters

Plays the provided song. Stops the current one. Loops infinitely.

### STOP_SONG

Instant

Values: None

Example: &STOP_SONG

If music is currently playing, stop it!

### ADD_EVIDENCE

Instant

Values: [Evidence](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#evidence)

Example: &ADD_EVIDENCE:Plumber_Invoice

Adds the provided evidence to the court record.

### REMOVE_EVIDENCE

Instant

Values: [Evidence](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#evidence)

Example: &REMOVE_EVIDENCE:Plumber_Invoice

Removes the provided evidence from the court record.

### ADD_RECORD

Instant

Values: [Actor](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#actors)

Example: &ADD_RECORD:Jory

Adds the provided actor to the court record.

### PRESENT_EVIDENCE

Instant

Values: None

Example: &PRESENT_EVIDENCE

Forces the evidence menu open and doesn't continue the story until the player presents evidence.

### SUBSTITUTE_EVIDENCE

Instant

Example: &Plumber_Invoice

Values: [Evidence](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values#evidence)

Substitutes the provided evidence for their substitute.