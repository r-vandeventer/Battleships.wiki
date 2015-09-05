###GameLogic 

This is the method which starts the game. It opens a graphics window using SwinGame, loads the necessary resources and plays the game music. The method has a while loop to handle user input when the user closes the game it stops the music and frees the resources. 

###GameResources

This method loads all the resources required for the game.Loads fonts, images, sounds, music.The method also frees all the resources when the game is ending 
	
###GameController 

This method is used to manage user input and controlling the game (managing attacks, misses, ai attacks etc). It also displays the current state of the game
	
###GameState 

This method holds all the states of the game, the different states are 

* Viewingmainmenu
* Viewinggamemenu
* Viewinghighscores
* Alteringsettings
* Deploying
* Discovering
* EndingGame
* Quitting

###EndingGameController

This method is called when the game is ending. The method notifies if the user has won or lost and handles user input (esc key, left mouse click and return key ) to store the users score and end the current state.
	
###DiscoveryController

This method handles the battle phase of the game. Handles user input (esc and left click). Does the 'attacking' of the user.
* (DrawDiscovery = ?)
	
###DeploymentController

This method control the deployment of ships at the start of the game.Draws the deployment grid for the user to enables the user to select a ship and move within the grid.

###HighScoreController

This method stores the user's high score, displays the high scores of the game. Handles user input when on high score screen as well as determines if the user's score is a high score.
	
###MenuController

This method draws all the menus in the game and handles user input for the menus.
	
###UtilityFunctions 

This method provides the methods for mouse clicks, updates animations (adding and stopping animations)
	
###ShipName

This method contains all the names of the ships in the game. Each ship also has number indicating the number of grids the ships takes.

###TileView 

As the gird is divided into tiles, this method provides the 'states' of the tiles. The states are, 

* Sea
* Miss
* Ship
* Hit
	
###ResultOfAttack

This method contains the result of an attack. The results are,

* Hit
* Miss
* Detroyed
* ShotAlready
* Gameover

###Direction

This method contains the direction a ship can be moved in the grid.
* LeftRight
* UpDown
	
###AIOption

This method contains the levels of the AI in the game 

* Easy
* Medium
* Hard
	
###ISeaGrid

Defines the read only interface of the grid. This file enables each player to see and attack their opponents grid.

###AttackResult

This method gives the necessary results after the user/AI makes a shot. Has the row and column where attack took place.
	
###SeaGridAdapter

###BattleShipsGame

This method adds the two players to the game, have their ships deployed. Switch players after an attack (if missed). Assigns the enemy grid to each players. Will also check if a player has been destroyed 
	
###Ship 

This method gives all the details about the ships. Gives the size, hits taken, row & column its in, direction, if its deployed or destroyed.
	
###Tile

A tile knows its location on the grid. This class will determine if the attack was on a ship.

###AIMediumPlayer

This is the medium level AI, in this level the AI player will destroy a ship if found. The AI has two states which are searching for a ship and targeting a ship. The Player will generate random coordinates to attack only if it hasn't found a ship or has destroyed a ship and is finding for a new one.
	
###AIPlayer 

This is the easy level AI, in this level the player can randomly deploy ships and can generate random tiles to shoot.

###SeaGrid

This is the grid in which both players ships are being deployed. This method provides the number of ships destroyed, check if all the ships are deployed, moves ships within the seagrid,  adds a ship to the seagrid.
	
###AIHardPlayer 

This is the hard level AI, the AI will know the direction of the ship if it has hit two tiles and will destroy the ship. The AI also can recognise if it has hit multiple ships or just one ship.
