For the existing codebase:


* AIHardPlayer.vb
* AIMediumPlayer.vb
* AIOption.vb
* AIPlayer.vb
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






## Issues with the current codebase's comments

1. The comment describing the purpose of the SeaGridAdapter class is confusing. It needs to be reworded so it's easier to understand what it does

2. AIPlayer > Location class - Comments for the shared operators don't explain enough. Comments for the two operators should explain the **'why'** as well as the 'how' for the code below.

3. 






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

1. Tile.vb - Reword the comment above the constructor 
2. Shipname.vb - Fix spelling mistakes in the comments
3. AIOption.vb - Reword the comment describing the Hard difficulty so it more accurately describes what it does.
4. AIPlayer.vb - Fix spelling mistakes in the comments
5.