#List of Files
##Resource Files
###Fonts
All of these are fonts that the game can use.
* Arial:
* Cour:
* ffaccess:
* maven_pro_regular:

###Pictures
All of these are pictures that appear in the game
* Deploy:
* Deploy_Button_HI:
* Deploy_dir_button_horiz:
* Deploy_dir_button_vert:
* deploy_play_button:
* deploy_randomize_button
* Discover:
* Explosion:
* Loader_empty:
* Loader_full:
* Main_page:
* Ship_deploy_horiz_1:
* Ship_deploy_horiz_2:
* Ship_deploy_horiz_3:
* Ship_deploy_horiz_4:
* Ship_deploy_horiz_5:
* Ship_deploy_vert_1:
* Ship_deploy_vert_2:
* Ship_deploy_vert_3:
* Ship_deploy_vert_4:
* Ship_deploy_vert_5:
* Splash:
* SplashBack:
* SwinGameAni.jpg:

###Sounds
These are the sounds that play during the game.
* Error:
* Hit:
* Horrordrone:
* Lose:
* Sink:
* SwinGameStart.ogg:
* Watershot:
* Winner:

## Build Files:
These files are what builds the games, cleans the build and run the game.
* Build.sh
* Clean.sh
* Run.sh

##Game Files
* DeploymentController: Handles the controlling of what the player does during the deployment phase.
* DiscoveryController: Handles the battle phase of the game.
* EndingGameController: Handles the interactions at the end of a game.
* GameController: Controls the game, managing user input and displays the current state of the game.
* GameLogic: This starts the game when run.
* GameRescources: Loads all of the resources that the game uses.
* GameState: Represents the state of the game.
* HighScoreController: Handles the high score data for the game.
* MenuController: Draws the user interface of the different menus of the game.
* UtilityFunctions: Includes a number of utility functions for the interaction and drawing of the game.

##Model Files
* AIHardPlayer: Handles the hard difficulty of the AI.
* AIMediumPlayer: Handles the medium difficulty of the AI.
* AIOption: The different AI difficulties.
* AIPlayer: Handles what the AI does in the game.
* AttackResult: Handles what is done after a shot has been made.
* BattleShipsGame: Handles both AI and player are added, that all ships are deployed before start of game, allows the player to shoot and swap turns, will also check the status of the players ships.
* Direction: The different directions for the ships.
* ISeaGrid: Sets the grid to read only so that the play can see and attack the opponents grid.
* Player: Gives the player its own grid that can see the enemy grid, checks whether all ships are deployed and whether they are destroyed.
* ResultOfAttack: An enumeration of the different results of an attack.
* SeaGrid: A grid on which all of the ships are deployed.
* SeaGridAdapter: Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* Ship: The details of a ship.
* ShipName: The names of all the ships in the game.
* Tile: Knows it location on the grid, if it has a ship on it and whether it has been shot before.
* TileView: The values of a tile.