# Word list
This document is inspired by the [Google Developer Documentation Style Guide word list](https://developers.google.com/style/word-list).

👍 denotes **recommended** or **correct** examples and usually offers alternatives to...  
👎 which denotes **not recommended** or **incorrect** usages

## Actor
Runtime object consisting of [ActorData](#ActorData) and an `ActorController` representing said data in-game.

- 👍 *"After a [Stage](#Stage) is loaded, an [Actor](#Actor) instance is created for each [Slot](#Slot) and filled with the relevant [ActorData](#ActorData) specified in that [Story](#Story)."*  
- 👎 *"You can change the sprite of the Arin-[Actor](#Actor) in Unity."* (Incorrect, as [ActorData](#ActorData) is actually being referenced here.)


## ActorData
A [`ScriptableObject`](https://docs.unity3d.com/Manual/class-ScriptableObject.html) representing all data for a character like `Arin`, `Dan` or `Tutorial Boy` (including sprites, info like age, name, shouts and color of dialogue box when speaking).

- 👍 *"You can change the sprite of Arin inside his [ActorData](#ActorData) object in Unity."*


## Evidence
A [`ScriptableObject`](https://docs.unity3d.com/Manual/class-ScriptableObject.html) representing all data for a character like `Stolen Dinos`, `Jory Sr's Letter` (including sprites or info like name and description text).

- 👍 *"You can change the sprite of Jory Sr's Letter inside the [Evidence](#Evidence) object in Unity."*


## Scene
A [Unity scene](https://docs.unity3d.com/Manual/CreatingScenes.html).

- 👍 *"When the user has finished the game, we'll load the `Credits` scene so all other objects are destroyed."*
- 👎 *"A BGScene consists of a background and slots for Actors."* (Incorrect, as [Stage](#Stage) should be used here.)


## Slot
Can also be called **Actor Slot**.

A position inside a [Stage](#Stage) that can be filled with an [Actor](#Actor).  

- 👍 *"The TMPHCourt [Stage](#Stage) has three slots: `Defense`, `Prosecution` and `Witness`"*


## Script
Files containing C# code.

- 👍 *"We have tests for scripts which are fairly simple and tests for scenes that require a bigger setup."*
- 👎 *"The narrative of our game is controlled via Inky Scripts."* (Incorrect, as [Story](#Story) is actually being referenced here.)


## Stage
A combination of background image and slots for [Actors](#Actor).

- 👍 *"The new 10 Minute Power Hour [Stage](#Stage) is not ready yet, we still need to update the position of the [Slots](#Slots)"*


## Story
.JSON or .INK files for [Inkle's Scripting Language](https://www.inklestudios.com/ink/) used to control the narrative inside the game.

- 👍 *"To easily test this new functionality, I have created a simple two-line Story you can find in the `Tests` folder."*