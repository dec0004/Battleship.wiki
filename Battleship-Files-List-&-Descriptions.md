# src folder:

## DeploymentController
 Controls the player's actions during the deployment phase:
* select and deploy ships
* change ship direction
* end deployment

## DiscoveryController
Handles the battle phase:
* handles input during the discovery phase
* if the mouse is clicked that location is 'attacked'
* determines whether attack was successful or not

## EndingGameController
Manages interactions at the end of a game:
* shows win/lose ratio
* Shows high score

## GameController
Controls the game, user input and displays current state of the game:
* start a new game
* exit game
* creates AI
* refreshes grid after changes
* waits for attacks to complete and displays results/sound
* switches from deployment mode to battle mode
* AI attacks
* checks results of attacks from AI and player
* reads key and mouse input depending on state of game
* change from different game states
* sets level difficulty

## GameLogic
Opens up the graphics window and loads the resources

## GameResources
Populates the window with custom font, images and sounds

## GameState
Represents the state of the battleship game play. Determines what the player is doing:
* viewing the main menu
* viewing the game menu
* viewing the high scores
* editing settings
* deploying, discovering or ending the game
* quitting the game

## HighScoreController
Responsible for displaying and collecting high score information:
* keeps the player name and score together
* scores are compared for scorting
* high scores are loading from a text file
* high scores are saved into the text file
* checks whether a player's score is a high score and displays it

## MenuController
Handles the drawing and user interactions from the game menus:
* text captions for menu items
* draws the main menu, game menu and settings menu to the screen
* draws buttons associated with menus
* determines if a mouse is over one of the menu buttons, and whether it has been clicked
* displays different menus depending on which button is clicked

## UtilityFunctions
Methods for drawing and interacting with the mouse:
* determines if the mouse is in a certain rectangle, and checks the position
* draws the player's grid and ships
* draws a field using the grid and the player's ships
* draws a field showing attacks made and player ships' locations


