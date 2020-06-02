 Requirements for the game are as addressed below: 

1.	**Starting Page:** The game opens to a starting page which includes animations and the title of the game. 

2.	**Game Options/Main Menu:** This page has control of all the functions in the game. Input from user would be used to move further. The user will be provided with below options: 
	**Start Game:** Option to start a new game 
Game mode: The user will be asked for number of players playing the game 
	**Load Game:** Start or play initially saved game. (The games for players can be saved using password protection to avoid unauthorized users entering the game)  
	**Resume Game:** Continue playing from where the game was left 
	**Exit:** Exit the game application program 
 
3.	**Game Layout:** A layout of the game is displayed as mentioned below. 
	A (10x10) grid square board to play the game. 
	6 snakes and 6 ladders fixed at different positions 
	A 6-sided dice is used. The number on the dice will be shown on the screen whenever the dice is rolled.  
	Pointers resembling players moving on the board as per their turn. (Pointers will have different colors to distinguish one player from another).  

4.	**Player’s Information:** The user is prompted with an option to add their personal information before starting the game.  
	Player’s name 
	Player’s age  

5.	**Playing a game:**  
	The game should prompt a respective player to roll a dice. A command is required from player to initiate a roll. 
	Each player should be able to roll a six-sided dice alternately. 
	The squares are numbered 1 to 100 and each player should start moving from 1 towards 100. 
	Obtaining either 1 or 6 on the dice gives the player a chance to move forward from the starting point. 
	If a player fails to get1 or 6, the game notifies him, and his position remains the same.  
	A player should get a consecutive turn if he gets dice value 6 
	If a player lands at the block with a climbing point of the ladder, the pointer should directly take him to the top of the ladder 
	If a player lands at the block with face side of the snake, the pointer should directly take him down to the tail of the snake 
	A player should be declared winner when he reaches 100. 
	The player reaching anywhere less than 100, should not be declared a winner.   
(Condition: If a player reaches 97, he can move forward only if he gets 3 or less than 3.  He cannot move forward if he gets more than 3.) 
 
6.	**Displaying Score: **
	Score Board: The current position of each player should be displayed as a score throughout the game. 
	The winner should be displayed at the end of the game. 
 
7.	**End of Game:** After finishing the game, the player should be prompted to either start a new game or go to the main menu. 
