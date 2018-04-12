## Validating that the code functions the same as before the conversion

The steps that we will take to validate the code:

### 1. Scan the files.

Quickly scan through all the files to see if there are any obvious errors created by the conversion of the codebase. Add them to list below.

### 2. Check functions.

Check the functions listed below* and compare both the old and new versions to see if they behave the same way. Once done, cross them on the checklist below. **NOTE: What functions should we check?** 



&nbsp;

## Checklist

### DeploymentController

* ~~HandleDeploymentInput~~ - Done
* ~~DoDeployClick~~ Done
* ~~DrawDeployment~~ - Done - **NOTE: There were lines of code that were commented out. They no longer are in the new version**
* ~~GetShipMouseOver~~ - Done

### DiscoveryController

* ~~HandleDiscoverInput~~ - Done
* ~~DoAttack~~ - Done
* ~~DrawDiscovery~~ - Done

### EndingGameController

**NOTE: Needs to be fixed. This file is identical to DiscoveryController.cs for some reason. Check git history and revert to an older version if possible.**

### Add more here


&nbsp;

## Issues that were found to be created by converting the codebase to C#.

1. ~~Player.cs > RandomizeDeployment function - the nested if statement couldn't be translated. Needs to be fixed manually~~ Done - Hannah

2. SeaGridAdapter.cs > Constructor - Code in line 15 could not be translated. Needs to be fixed manually

3. AIHardPlayer.cs > RemoveShotsAround function - Other functions have been moved into the scope of this function during conversion. Remove those functions.

4. ISeaGrid.cs - Whole class file needs to be fixed

5. Player > IsDestroyed - the property is missing code. Currently it returns nothing

6. EndingGameController - Needs to be fixed. This file is identical to DiscoveryController.cs for some reason. Check git history and revert.