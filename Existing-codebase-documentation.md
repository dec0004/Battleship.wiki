For the existing codebase:


* AIHardPlayer.vb - Done
* AIMediumPlayer.vb - Done
* AIOption.vb
* AIPlayer.vb - Done
* AttackResult.vb
* BattleShipsGame.vb
* Direction.vb - Done - Fine
* ISeaGrid.vb
* Player.vb
* ResultOfAttack.vb - Done - Fine
* SeaGrid.vb
* SeaGridAdapter.vb
* Ship.vb
* ShipName.vb - Done 
* Tile.vb - Done - All functions well commented
* TileView.vb - Done


* DeploymentController.vb
* DiscoveryController.vb
* EndingGameController.vb
* GameController.vb
* GameLogic.vb
* GameResources.vb
* GameState.vb
* HighScoreController.vb
* MenuController.vb
* UtilityFunction.vb






## Major issues with comments/documentation in the current codebase

1. The comment describing the purpose of the SeaGridAdapter class is confusing. It needs to be reworded so it's easier to understand what it does

2. AIPlayer > Location class - Comments for the shared operators don't explain enough. Comments for the two operators should explain the **'why'** as well as the 'how' for the code below.

3. AIMediumPlayer > GenerateCoords function - Comment describing the do while loop should be changed to better describe what the exit conditions are. Once done, also copy/paste the new comment to the AIHardPlayer > GenerateCoords function.

4. AIHardPlayer > Target class > Source property - Comment should better describe what the Source property is and what it's used for.

5. AIHardPlayer > ProcessDestroy function - Add a comment that states the purpose of the foundOriginal variable.

6. AIHardPlayer > ProcessDestroy function - The comment about the if statement doesn't properly explain what it does. Reword it so it's easier to understand. Also add more for the foreach statement.

7. Player - The comment summarising the player class the following text: "A Player can also attach." Complete the sentence.

8. 






.

.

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


### 2. Get rid of or trim down excessive comments

Some files have too much space taken up by comments. Change the files below so that most of the comments are inline:

* TileView.vb
* ResultOfAttack.vb
* AIOption.vb
* Direction.vb


### 3.




### Other quick fixes to do:

Once each is fixed, please strike through them. For example; * ~~Add quick fixes section~~ 

* Tile - Reword the comment above the constructor
* Shipname - Fix spelling mistakes in the comments
* AIOption - Reword the comment describing the Hard difficulty so it more accurately describes what it does.
* AIPlayer - Fix spelling mistakes in the comments
* AIMediumPlayer - Fix spelling mistakes in the comments
* AIHardPlayer > Target class - Add a comment for the constructor
* AIHardPlayer - Update the comment above the AIStates enumeration so that it's correct
* AIHardPlayer - Reword the comment for the RemoveShotsAround and ProcessHit functions so they're easier to read
* AIHardPlayer - Fix spelling errors/grammatical mistakes in the comment describing the MoveToTopOfStack function
* 