For the existing codebase:


* AIHardPlayer.vb
* AIMediumPlayer.vb
* AIOption.vb
* AIPlayer.vb
* AttackResult.vb
* BattleShipsGame.vb
* Direction.vb
* ISeaGrid.vb
* Player.vb
* ResultOfAttack.vb
* SeaGrid.vb
* SeaGridAdapter.vb
* Ship.vb
* ShipName.vb
* Tile.vb 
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

## Changes that need to be made when converting to C#:

### 1. Comments must be changed to meet the conventions we're using for this project. Replace all comments so that they are like so:

```
// Comment here
code here
```

**Let's convert an existing comment as an example:**

```
    ''' <summary>
    ''' Has the tile been shot?
    ''' </summary>
    ''' <value>indicate if the tile has been shot</value>
    ''' <returns>true if the tile was shot</returns>
    Public Property Shot() As Boolean
```

**Will become:**
```
    // Has the tile been shot? Return true if the tile was shot
    Public Property Shot() As Boolean
```
2. 
