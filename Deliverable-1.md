## ### # ## **# Problem Statement: **

Due to COVID 19 pandemic and its effects, people are isolated, stressed and worried. To provide a feeling of competency, autonomy and to relieve stress, we propose a game as the best time killing application. We chose snakes and ladders for our project as it is a classic and easy game to play. We will be simulating the game using C Programming language. The main idea is to reciprocate a board game into an online game application for easy access. 
  
Below are the rules of the game under which we will design an application.   
1.	Snakes and ladders game is a grid of 10 x10 squares. The entire grid is numbered from 1 to 100. 
2.	It is a multi-player game. 2 or more players are required.  
3.	Each player takes turns to roll a six-sided dice. The player moves as many squares forward as number on the dice. 
         A player gets a consecutive turn if player gets a six. 
4.	Each player starts at 1. Each player needs to roll 1 or a 6 to start playing the game. 
5.	If a player’s counter lands at bottom of ladder, the player moves to top of ladder.  
6.	If a player’s counter lands on a snake, then player must slide down the snake. 
7.	Player whose counter reaches number 100 first is the winner. 
  
## **# Requirements: **

 Requirements for the game are as addressed below: 

1.	Starting Page: The game opens to a starting page which includes animations and the title of the game. 

2.	Game Options/Main Menu: This page has control of all the functions in the game. Input from user would be used to 
        move further. The user will be provided with below options: 
	Start Game: Option to start a new game 
        Game mode: The user will be asked for number of players playing the game.
	Load Game: Start or play initially saved game. (The games for players can be saved using password protection to 
                   avoid unauthorized users entering the game). 
	Resume Game: Continue playing from where the game was left. 
	Exit: Exit the game application program.
 
3.	Game Layout: A layout of the game is displayed as mentioned below.
	A 10x10 grid square board to play the game. 
	6 snakes and 6 ladders fixed at different positions.
	A 6-sided dice is used. The number on the dice will be shown on the screen whenever the dice is rolled.  
	Pointers resembling players moving on the board as per their turn. (Pointers will have different colors to 
        distinguish one player from another).  

4.	Player’s Information: The user is prompted with an option to add their personal information before starting the 
        game.  
	Player’s name 
	Player’s age  

5.	Playing a game:  
	The game should prompt a respective player to roll a dice. A command is required from player to initiate a roll. 
	Each player should be able to roll a six-sided dice alternately. 
	The squares are numbered 1 to 100 and each player should start moving from 1 towards 100. 
	Obtaining either 1 or 6 on the dice gives the player a chance to move forward from the starting point. 
	If a player fails to get1 or 6, the game notifies him, and his position remains the same.  
	A player should get a consecutive turn if he gets dice value 6. 
	If a player lands at the block with a climbing point of the ladder, the pointer should directly take him to the 
        top of the ladder. 
	If a player lands at the block with face side of the snake, the pointer should directly take him down to the tail 
        of the snake.
       A player should be declared winner when he reaches 100. 
	The player reaching anywhere less than 100, should not be declared a winner.   
        (Condition: If a player reaches 97, he can move forward only if he gets 3 or less than 3.  He cannot move forward 
        if he gets more than 3.) 
 
6.	Displaying Score: 
	Score Board: The current position of each player should be displayed as a score throughout the game. 
	The winner should be displayed at the end of the game. 
 
7.	End of Game: After finishing the game, the player should be prompted to either start a new game or go to the main 
                     menu. 

**## Releases:**

This application will be released in two releases as mentioned below. 

### 	Release1(V1.0): 

This release will have implementation of requirements with higher priority.

•	Start game: 
        A player will be able to start a new game after entering number of players.

•	Layout: 
	A 10x10 grid square board to play the game will be displayed.
	6 snakes and 6 ladders fixed at different positions. 
	The rolled number on dice will be displayed.

•	Play game: 
	All the players will be able to roll a six-sided dice alternately.
	Players will be able to move forward depending on the number on dice starting from 1 to 100.
	The player will not be able to move from starting point without getting 1 or 6 on the dice.
	Notification will be displayed if player gets to fail 1 or 6.
	A player will get a consecutive turn if he gets dice value 6.
	The player will go to the top of the ladder whenever he reaches bottom of the ladder.
	The player will go to the tail of snake whenever he reaches face of the snake.
	A player will be declared winner when he reaches 100.
	The player reaching anywhere less than 100, will not be declared a winner.

•	Score:
	Current position of each player will be displayed.
	Winner will be displayed at the end of the game.
 
•	End game:
	Options for a player to start a new game or go to the main menu will be displayed after finishing the game. 


### 	Release 2(V2.0): 

This release will have implementation of requirements with lower priority: 

•	Title and animation:
	The opening page will be displayed with animations and the title of the game. 

•	Main options:
	Start game, Load game, Resume and exit options will be displayed to the user. Input from the user necessary.
	Load game: The player will be able to open saved game from main menu after providing password.
	Resume game: The player will be able to resume game from where he left after clicking resume option from main 
                     menu.
	Exit game: The player will be able to exit the game from main menu.

•	Player’s information:
	Players will be able to add their personal information before starting the game like name, age etc.

•	Save game:
	A player will be able to save a game with a password.










