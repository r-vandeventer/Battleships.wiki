###GameLogic 

This is the method which starts the game. It opens a graphics window using SwinGame, loads the necessary resources and plays the game music. The method has a while loop to handle user input when the user closes the game it stops the music and frees the resources. 

###GameResources

This method loads all the resources required for the game.Loads fonts, images, sounds, music
The method also frees all the resources when the game is ending 
	
###GameController 

This method is used to manage user input and controlling the game (managing attacks, misses, ai attacks etc). It also displays the current state of the game

	
###GameState 

This method holds all the states of the game, the different states are 
*Viewingmainmenu
*Viewinggamemenu
*Viewinghighscores
*Alteringsettings
*Deploying
*Discovering
*EndingGame
*Quitting

###EndingGameController

This method is called when the game is ending. The method notifies if the user has won or lost and handles user input (esc key, left mouse click and return key ) to store the users score and end the current state.
	
###DiscoveryController

This method handles the battle phase of the game. Handles user input (esc and left click). Does the 'attacking' of the user. (DrawDiscovery = ?)
	
###DeploymentController

This method control the deployment of ships at the start of the game. Enables the user to select a ship and move within the grid.

###HighScoreController

This method stores the user's high score, displays the high scores of the game. Handles user input when on high score screen as well as determines if the user's score is a high score.
	
###MenuController

This method draws all the menus in the game and handles user input for the menus.
	
###UtilityFunctions 

This method provides the methods for mouse clicks, updates animations (adding and stopping animations)
