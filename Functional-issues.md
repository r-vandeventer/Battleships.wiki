* Moving ships on the grid is cumbersome, ships would not move to the specific grid square the 
User wants.

* When in game, user has to use ESCAPE key to go to the menu. A button must be implemented or user 
Must be informed on how to get the menu when in game.

* No confirmation which level is selected, no confirmation even after selecting AI level.

* No high scores are being recorded

* No back button/method to go back to the main menu

* No easy AI player is selected only Medium and Hard AI players are chosen

GameController - StartGame()
		
		        'create the players
		        Select Case _aiSetting
		            Case AIOption.Medium
		                _ai = New AIMediumPlayer(_theGame)
		            Case AIOption.Hard
		                _ai = New AIHardPlayer(_theGame)
		            Case Else
		                _ai = New AIHardPlayer(_theGame)
		        End Select
		
MenuController - PerformSetupMenuAction
		
		 Private Sub PerformSetupMenuAction(ByVal button As Integer)
		        Select Case button
		            Case SETUP_MENU_EASY_BUTTON
		                SetDifficulty(AIOption.Hard)
		            Case SETUP_MENU_MEDIUM_BUTTON
		                SetDifficulty(AIOption.Hard)
		            Case SETUP_MENU_HARD_BUTTON
		                SetDifficulty(AIOption.Hard)
		        End Select
		        'Always end state - handles exit button as well
		        EndCurrentState()
		    End Sub
		


