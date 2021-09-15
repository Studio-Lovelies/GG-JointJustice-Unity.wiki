# How to use inky

Using inky itself is quite easy, and is fully documented.
- [Basic tutorial](https://www.inklestudios.com/ink/web-tutorial/)
- [Full Documentation](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md)

We support all inky functionality, so feel free to go nuts with it.

# How to write a dialogue script

Within GG-JJ Unity, inky is extended. Writing any regular line will cause it to become a spoken line, which supports full markdown as detailed [here](http://digitalnativestudios.com/textmeshpro/docs/rich-text/). We also support Director-Actions, which can be used to manipulate the scene. 

Using an Action is done by starting the line with '&'. Then, in full caps, the name of the action. Most actions support parameters, or values, as well. They are using by following the action with ':', and then any parameters, separated by ','. For example:

![Boners](https://i.imgur.com/vDSUzXq.png)

You can introduce branching paths using choices. When doing so, make sure that a choice is marked as "+ [Choice Text]". If you don't do this, inky will interpret it as a spoken line after choosing it.

# How to write a cross examination script

Cross examination scripts work a bit different. You can't introduce normal choices. Instead, all choices encountered act as a "Continue, press, or present evidence" moment. The first choice is always the "Continue" choice, the second choice is always the "Press witness" choice, and any other choices are considered "evidence" choices. When adding evidence choices, please make sure the names line up correctly to the names detailed in [preset values](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/wiki/Preset-Values). Note, you can add both actor names and evidence names for this. It is also important to make sure you completely re-do the entire scene state (background, actor, pose, emotion, etc.) with every line knot. If you do not do this, the system might trip up when coming back from a sequence where the player presented incorrect evidence, or from a "press" choice.

As an example, please see this part of the first Ross Cross examination:

![titties](https://i.imgur.com/o2cDzaj.png)

Note that on a continue, it leads to the next line. On a press, it leads to the press part of that line, which then leads back to the next line in the sequence (or the ending, as is the case on line 3. On line 4, you can see an example of how to use evidence. The third option is presented as "Attorneys_Badge". When presenting the attorney badge on this line specifically, it will branch off into a small sequence where ross talks about how lovely the badge is.