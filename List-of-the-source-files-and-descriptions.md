## This page includes all the source files and their use for the game. 

1.	DeploymentController.vb – Controls Players Actions
2.	DiscoveryController.vb – Handles the Battle phase
3.	EndingGameController.vb - is responsible for managing the interactions at the end
4.	GameController.vb – is responsible for controlling the game, managing user input, and displaying the current state of the game
5.	GameLogic.vb – 
6.	GameResource.vb – includes all the game resources such as, images, sounds, music, fonts etc. 
7.	GameState.vb - represent the state of the Battleships game play
8.	HighScoreController.vb - Controls displaying and collecting high score data
9.	MenuController.vb - handles the drawing and user interactions
10.	UtilityFunctions.vb – includes a number of utility methods for drawing and interacting with the mouse
11.	AIHardPlayer.vb - AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles
12.	''' that have been hit.
13.	AImediumPlayer.vb - The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
14.	AlOption.vb - The different AI levels
15.	AlPlayer.vb - The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles
16.	AttackResult.vb - AttackResult gives the result after a shot has been made
17.	BattleShipsGame.vb - The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
18.	Directon.vb - The direction the ship can be oriented
19.	ISeaGrid.vb - The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
20.	Player.vb - Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
21.	ResultOfAttack.vb - The result of an attack
22.	SeaGrid.vb - The SeaGrid is the grid upon which the ships are deployed
23.	SeaGridAdapter.vb - The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
24.	Ship.vb - A Ship has all the details about itself. For example, the shipname, size, number of hits taken and the location. It can add tiles, remove, hits taken and if its deployed and destroyed.
25.	ShipName.vb - The names of all the ships in the game
26.	Tile.vb - Tile knows its location on the grid, if it is a ship and if it has been shot before
27.	TileView.vb - The values that are visible for a given tile.
