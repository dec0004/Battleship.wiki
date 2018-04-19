## Overview of current comments/documentation

The comments in the code base are up to date. Most blocks of code have comments explaining what they're used for. 

Some functions and variables that are simple or self-explanatory have no comments, and should probably stay that way. Most of the functions/variables in GameResources for example. 

Some comments can be removed/minimised in the interest of saving space. Most of the public properties, for example, are easy to understand therefore don't need much comments.

There are a few issues that need to be fixed.

&nbsp;

## Major issues with comments/documentation in the current codebase

Some comments in the code have grammatical errors or simply don't explain well enough what the code is doing/used for. As a result, the code is much more difficult to read and understand. The issues found below are issues that need to be fixed:

&nbsp;

1. AIPlayer > Location class - Comments for the shared operators don't explain enough. Comments for the two operators should explain the **'why'** as well as the 'how' for the code below.

2. ~~AIMediumPlayer > GenerateCoords function - Comment describing the do while loop should be changed to better describe what the exit conditions are. Once done, also copy/paste the new comment to the AIHardPlayer > GenerateCoords function.~~ Done - Huseyin

3. ~~AIHardPlayer > Target class > Source property - Comment should better describe what the Source property is and what it's used for.~~ Done - Huseyin

4. ~~AIHardPlayer > ProcessDestroy function - Add a comment that states the purpose of the foundOriginal variable.~~ Non-issue

5. ~~AIHardPlayer > ProcessDestroy function - The comment about the if statement doesn't properly explain what it does. Reword it so it's easier to understand. Also add more for the foreach statement.~~ Non-issue

6. ~~Player - The comment summarising the player class the following text: "A Player can also attach." Complete the sentence.~~ Done - Huseyin

7. ~~Player - Both GetShipEnumerator and GetEnumerator functions have the same comment. This is most likely due to both the functions behaving exactly the same way.~~ - **Non-issue regarding documentation. One of the functions will need to be removed later.**

8. ~~Player > RandomizeDeployment - The comment above the for each loop has a spelling/grammatical mistake that makes it hard to read.~~ Done - Huseyin

9. ~~GameResources > ShowMessage - It's hard to immediately understand what the function does or is used for exactly since there's not a single comment. Add a quick describing what it's used for.~~ Done - Huseyin

10. ~~MenuController - Both HandleMainMenuInput and HandleSetupMenuInput functions have the exact same comment, yet two clearly different behaviours.~~ Done - Added comments to better describe what HandleSetupMenuInput() does - Huseyin 

11. ~~MenuController - Comments use the word 'level' to refer to the height of menu buttons. Can be confusing since level can also refer to a game level, AI level, etc. Replace instances of level with height OR explicitly state that level refers to the height.~~ Done - Huseyin

12. ~~Ship > constructor function - It's not clear why a new list of tiles is created. Add a comment that states why it's created.~~ Done - Huseyin

13. ~~DeploymentController - It's hard to understand what some of the constants are used for. Add inline comments to them.~~ Not needed

14. ~~SeaGridAdapter - Reword the class'es summary.~~ Done - Huseyin

&nbsp;

## Changes that need to be made when converting to C#:

### 1. Comments must be changed to meet the conventions we're using for this project. 

Replace all comments so that they are like so:

```
// Comment here
code here
```

Let's convert an existing comment as an example:

```
    ''' <summary>
    ''' Has the tile been shot?
    ''' </summary>
    ''' <value>indicate if the tile has been shot</value>
    ''' <returns>true if the tile was shot</returns>
    Public Property Shot() As Boolean
```

Will become:
```
    // Has the tile been shot? 
    // Return true if the tile was shot
    Public Property Shot() As Boolean
```

&nbsp;

### 2. Get rid of or trim down excessive comments

Some classes have too much space taken up by comments. Edit the classes below so that most of the comments are inline:

* ~~TileView~~ Done - Huseyin
* ~~ResultOfAttack~~ Done - Huseyin
* ~~AIOption~~ Done - Huseyin
* ~~Direction~~ Done - Huseyin
* ~~GameState~~ Done - Huseyin

&nbsp;

### Other quick fixes to do:

Once each is completed, please strike through them. For example; ~~Add quick fixes section~~ 

* ~~Tile - Reword the comment above the constructor~~ Done - Huseyin
* ~~Shipname - Fix spelling mistakes in the comments~~
* ~~AIOption - Reword the comment describing the Hard difficulty so it more accurately describes what it does.~~ Done - Hannah
* AIPlayer - Fix spelling mistakes in the comments
* ~~AIMediumPlayer - Fix spelling mistakes in the comments~~ Done - Hannah
* ~~AIHardPlayer > Target class - Add a comment for the constructor~~ Done - Hannah
* ~~AIHardPlayer - Update the comment above the AIStates enumeration so that it's correct~~ Done - Hannah
* ~~AIHardPlayer - Reword the comment for the RemoveShotsAround and ProcessHit functions so they're easier to read~~ Done - Hannah
* ~~AIHardPlayer - Fix spelling errors/grammatical mistakes in the comment describing the MoveToTopOfStack function~~ Done - Hannah
* ~~Player > Hits property - Add a brief comment describing what it does~~ Done - Huseyin
* ~~Player > Score property - Add a brief comment describing why the score is calculated the way it is~~ Done - Huseyin
* ~~MenuController - Fix spelling mistakes/grammatical errors~~ Done - Hannah
* ~~Ship - Fix spelling mistakes/grammatical errors in the summary~~ Done - Hannah
* ~~EndingGameController - Add quick comment explaining what the DrawField and DrawSmallField functions do~~ Done - Hannah
* ~~DiscoveryController - Fix spelling mistakes/grammatical errors~~ Done - Hannah
* ~~GameController - Fix spelling mistakes/grammatical errors~~ Done - Hannah
* ~~DeploymentController > HandleDeploymentInput - Add brief inline comments to each of the MouseInRectangle functions stating which button they're for~~ Done - Hannah
* ~~UtitilityFunctions - Add brief comments for each uncommented function~~ Done - Hannah
NOTE: line UtilityFunctions.AddAnimation(row, col, "Splash") - i think this name needs to be changed to 'Explosion' - please confirm - **Yeah it looks like it. We'll have to note it for when we're working on the code**
* ~~HighScoreController - Fix spelling mistakes/grammatical errors~~ Done - Hannah

## NOTE:

After converting the codebase to C#, some of the comments have disappeared. Comb through all the files and add the missing comments.

Files left:

* ~~AIHardPlayer~~ Done - Huseyin
* ~~AIMediumPlayer~~ Done - Huseyin
* ~~AIOption~~ Done - Huseyin
* **AIPlayer - NEEDS TO BE FIXED BEFORE WORKING ON COMMENTS**
* ~~AttackResult~~ Done - Huseyin
* ~~BattleShipsGame~~ Done - Huseyin
* ~~Direction~~ Not needed
* **ISeaGrid - NEEDS TO BE FIXED BEFORE WORKING ON COMMENTS**
* ~~Player~~ Done - Huseyin
* ~~ResultOfAttack~~ Done - Hannah
* ~~SeaGrid~~ Done - Hannah
* ~~SeaGridAdapter~~ Done - Huseyin
* ~~Ship~~ Done - Huseyin
* ~~ShipName~~ Not needed
* ~~Tile~~ Done - Huseyin
* ~~TileView~~ Done - Huseyin
* ~~DeploymentController~~ Done - Hannah
* ~~DiscoverController~~ Done - Hannah
* ~~EndingGameController~~ Done - Hannah
* ~~GameController~~ Done- Hannah
* ~~GameLogic~~ Not needed
* ~~GameResources~~ Done - Hannah
* ~~GameState~~ Done - Hannah
* ~~HighScoreController~~ Done - Hannah
* ~~MenuController~~ Done - Hannah
* ~~UtilityController~~ Done - Hannah
