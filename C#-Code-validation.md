This page is here to keep track of any issues created by converting the codebase to C#.

## Issues

1. ~~Player.cs > RandomizeDeployment function - the nested if statement couldn't be translated. Needs to be fixed manually~~ Done - Hannah

2. SeaGridAdapter.cs > Constructor - Code in line 15 could not be translated. Needs to be fixed manually

3. AIHardPlayer.cs > RemoveShotsAround function - Other functions have been moved into the scope of this function during conversion. Remove those functions.

4. ISeaGrid.cs - Whole class file needs to be fixed

5. Player > IsDestroyed - the property is missing code. Currently it returns nothing