# Knowledge Requirements
This document is best read with a basic understanding of...
 - **object-oriented programming**
 - **C#**
 - **Unity**-specific concepts like [`UnityEngine` and `UnityEditor` attributes](https://docs.unity3d.com/Manual/Attributes.html)

# Overview
This document outlines our approach to code style for this repository.  
It is **highly encouraged** to address violations if you stumble across them, while working on the codebase, even if your **PR is unrelated** or **code was originally written by another team-member**.

If you have suggestions or concerns regarding these rules, feel free to open up a new or participate in [already existing discussions](https://github.com/Studio-Lovelies/GG-JointJustice-Unity/discussions).

# Terminology
## PascalCase
Writing variable or method names, starting with an uppercase letter, and starting every subsequent word with an uppercase letter, without any `-`.  
For example: `DoTheThing()`

## camelCase
Writing variable or method names, starting with an lowercase letter, and starting every subsequent word with an uppercase letter, without any `-`.  
For example: `doTheThing()`

# Variables and methods
To keep the code neat and to the point, we want to make sure everyone uses the same styling for their code.

## Variables
* All variables must be written in [camelCase](#camelcase)
* Start all member variables with `_` to distinguish them from local variables
* Keep member variables private, and use properties to access them in code. If the variable needs to be changed in the editor, use `[SerializeField]` in front of it
* All properties should be in [PascalCase](#pascalcase)
* All variables should be declared on their own line

## Methods
* All methods must be written in [PascalCase](#pascalcase)
* A method's functionality should be deducible from its name
* Curly braces for method bodies start on **the next line**, on the **same indentation level** as the method declarations:
  ```cs
  private bool DoTheThing(int newThing)
  {
    return true;
  }
  ```
* Provide a summary for each method you write, which includes:
  * A small description of your method
  * A small description of each parameter
  * A small description of the return value

### Example
```cs
[SerializeField] private int m_veryCoolThing = 3;

/// <summary>
/// A function that performs some useless int magic
/// </summary>
/// <param name="newThing">The int to do magic with</param>
/// <returns>Whether the magic was successful</returns>
private bool DoTheThing(int newThing)
{
    int calculatedThing = newThing * m_veryCoolThing;
    return calculatedThing > m_veryCoolThing;
}
```

## Method invocations / member access
Static members should be accessed without qualifying the class name explicitly. ([MSDN on Style rule IDE0002](https://docs.microsoft.com/en-us/dotnet/fundamentals/code-analysis/style-rules/ide0002))
```cs
class Foo
{
    static void M1() { }
    static void M2()
    {
        // IDE0002: 'C.M1' can be simplified to 'M1'
        C.M1();

        // Fixed code
        M1();
    }
}
```

## Early return statements (nested `if`s)
Methods should first assert data is in an expected format and either `return` or create appropriate log messages.  
This enhances legibility and also forces developers to explicitly handle erroneous cases, reducing unexpected behavior down the line.

### Change
```cs
if (!_inkStory.canContinue)
{
    List<Choice> choiceList = _inkStory.currentChoices;

    if (choiceList.Count > 0)
    {
        _isAtChoice = true;
    }
}
```
### to
```cs
if (_inkStory.canContinue)
{
    return;
}
List<Choice> choiceList = _inkStory.currentChoices;

if (choiceList.Count <= 0)
{
    Debug.Log("No choices present, continue with linear story progression");
    return;
}
_isAtChoice = true;
```

# Organizing code and editors
To make sure designers can use our scripts to create scenes properly, and to make sure we can easily find the correct things in our own code, please use the following guidelines.

## Editor flags
* When creating a variable that needs to be exposed to the Unity editor, use `[SerializeField]` in front of it on the same line
* Use a `[Header(“HeaderName”)]` to group variables together in the editor if necessary
* Use `[Tooltip(“Content)]` only when not being redundant and adding non-inferable information (if you feel usage is superfluous)
* Use the `[Range(0, 2000)]` tag to limit the range of number variables in the editor. This has the side effect of adding a slider bar to it, so use it sparingly / where needed
* Use `[ReadOnly]` tag to make the value not editable in the editor. Good for debugging


## Code organization
* Use Unity events to notify other parts of the code so we can hook things together in a more modular way
* Use scriptable objects to create data structures which can be created by designers in editor
