For the existing codebase:


* AIHardPlayer.vb - Done
* AIMediumPlayer.vb - Done
* AIOption.vb - done
* AIPlayer.vb - Done
* AttackResult.vb
* BattleShipsGame.vb - Done
* Direction.vb - Done - Fine
* ISeaGrid.vb
* Player.vb - Done
* ResultOfAttack.vb - Done - Fine
* SeaGrid.vb
* SeaGridAdapter.vb
* Ship.vb - Done
* ShipName.vb - Done 
* Tile.vb - Done - All functions well commented
* TileView.vb - Done


* DeploymentController.vb - Done
* DiscoveryController.vb - Done
* EndingGameController.vb - Done
* GameController.vb - Done
* GameLogic.vb - Done
* GameResources.vb - Done
* GameState.vb - Done
* HighScoreController.vb
* MenuController.vb - Done
* UtilityFunction.vb



## Overview of current comments/documentation

Some functions and variables that are simple or self-explanatory have no comments, and should probably stay that way. Most of the functions/variables in GameResources for example.




## Major issues with comments/documentation in the current codebase

Some comments in the code have grammatical errors or simply don't explain well enough what the code is doing/used for. As a result, the code is much more difficult to read and understand. The issues found below are issues that need to be fixed:

&nbsp;


1. The comment describing the purpose of the SeaGridAdapter class is confusing. It needs to be reworded so it's easier to understand what it does

2. AIPlayer > Location class - Comments for the shared operators don't explain enough. Comments for the two operators should explain the **'why'** as well as the 'how' for the code below.

3. AIMediumPlayer > GenerateCoords function - Comment describing the do while loop should be changed to better describe what the exit conditions are. Once done, also copy/paste the new comment to the AIHardPlayer > GenerateCoords function.

4. AIHardPlayer > Target class > Source property - Comment should better describe what the Source property is and what it's used for.

5. AIHardPlayer > ProcessDestroy function - Add a comment that states the purpose of the foundOriginal variable.

6. AIHardPlayer > ProcessDestroy function - The comment about the if statement doesn't properly explain what it does. Reword it so it's easier to understand. Also add more for the foreach statement.

7. Player - The comment summarising the player class the following text: "A Player can also attach." Complete the sentence.

8. Player - Both GetShipEnumerator and GetEnumerator functions have the same comment. This is most likely due to both the functions behaving exactly the same way. Either change one of the comments or remove one of the functions.

9. Player > RandomizeDeployment - The comment above the for each loop has a spelling/grammatical mistake that makes it hard to read.

10. GameResources > ShowMessage - It's hard to immediately understand what the function does or is used for exactly since there's not a single comment. Add a quick describing what it's used for.

11. MenuController - Both HandleMainMenuInput and HandleSetupMenuInput functions have the exact same comment, yet two clearly different behaviours. 

12. MenuController - Comments use the word 'level' to refer to the height of menu buttons. Can be confusing since level can also refer to a game level, AI level, etc. Replace instances of level with height OR explicitly state that level refers to the height.

13. Ship > constructor function - It's not clear why a new list of tiles is created. Add a comment that states why it's created.

14. DeploymentController - It's hard to understand what some of the constants are used for. Add inline comments to them.

15. 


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
    // Has the tile been shot? Return true if the tile was shot
    Public Property Shot() As Boolean
```

&nbsp;

### 2. Get rid of or trim down excessive comments

Some classes have too much space taken up by comments. Edit the classes below so that most of the comments are inline:

* TileView
* ResultOfAttack
* AIOption
* Direction
* GameState

&nbsp;

### Other quick fixes to do:

Once each is completed, please strike through them. For example; ~~Add quick fixes section~~ 

* Tile - Reword the comment above the constructor
* Shipname - Fix spelling mistakes in the comments
* AIOption - Reword the comment describing the Hard difficulty so it more accurately describes what it does.
* AIPlayer - Fix spelling mistakes in the comments
* AIMediumPlayer - Fix spelling mistakes in the comments
* AIHardPlayer > Target class - Add a comment for the constructor
* AIHardPlayer - Update the comment above the AIStates enumeration so that it's correct
* AIHardPlayer - Reword the comment for the RemoveShotsAround and ProcessHit functions so they're easier to read
* AIHardPlayer - Fix spelling errors/grammatical mistakes in the comment describing the MoveToTopOfStack function
* Player > Hits property - Add a brief comment describing what it does
* Player > Score property - Add a brief comment describing why the score is calculated the way it is
* MenuController - Fix spelling mistakes/grammatical errors
* Ship - Fix spelling mistakes/grammatical errors in the summary
* EndingGameController - Add quick comment explaining what the DrawField and DrawSmallField functions do
* DiscoveryController - Fix spelling mistakes/grammatical errors
* GameController - Fix spelling mistakes/grammatical errors
* DeploymentController > HandleDeploymentInput - Add brief inline comments to each of the MouseInRectangle functions stating which button they're for.

Done by Huseyin Erozkan