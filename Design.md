![Game_Flow](https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders/blob/master/Images/Game_flow.png)

### Flow chart Explanation:
The above shown diagram is the main block diagram of the game. Simplicity and efficiency is the main agenda about building this game that we can obtain using the C programming language. The flow of the game begins from the main menu page where user input will be given to proceed further.  When a player wishes to play or start a game, he would start by adding the number of players and their personal information. The control passes to the main_game() function which has the maximum control of playing this game including all the rules, ending of the game and winner declaration. Apart from playing a new game, a player will have the option of loading a saved game which can be protected with a password to control unauthorized access to the game and the entire player’s data is saved in a data file. Also, the player will be able to exit the game with having an option of saving the game using password. Once the game is started, player will proceed to the main game where the execution of game takes place which is explained in the further flow charts.
Functions Defined
Below functions will be implemented as a part of our project:

**1. main():**
This function has controls of game. It calls functions for resume, new game, load game, and exit based on user’s input.
Input parameters: None
Return value: int (0 ,1)

**2. load_game():**
This function loads the initially saved game. User needs to provide a game name and password to load a game. get_password() function is called for password input and for matching the password and the game name with the data in the file players.dat.
Input parameters: None
Return value: void

**4. start_game:**
This is one of the options of menu which is opted when a person wants to start a new game. As soon as user opt for this function, he will be directed to main_game() function to start playing.
Input parameters: None
Return value: int (0 or 1)

**5. exit:**
This functionality is called when a person wants to leave the game application or when a person wants to save their game after finishing. The save_game() function will be called if a user says yes to the save prompt option. This option is embedded in the main_game() option.
Input parameters: None
Return value: void

**6. display_fstscr():**
This function generates the first screen with animation and name of the game when the program is executed. The control is in this function for few seconds, and then control goes to main function automatically.
Input parameters: None
Return value: void

**7. main_game():**
This function handles the game execution. It calls the draw_layout() function to display layout of the board, draw_snakesladders() function to print snakes and the ladders, roll_dice() function to get respective player’s position. The check_ snakesladders() function is called to check the snake and ladder position. Also, the winner is announced if any of the players reaches 100 in this function.
Input parameters: None
Return value: int (0 or 1)

**8. draw_layout():**
This function draws the layout of game. As soon as it gets the control, it prints the layout of the board and the control goes to main_game() function.
Input parameters: None
Return value: void

**9. draw_snakesladders():**
In this function, the snakes and ladders are drawn on the board. The snakes and ladders are represented with different colors.
Input parameters: None
Return value: int (0 or 1)

**10. roll_dice():**
This function rolls a dice whenever a key is pressed by user and returns an integer value as dice value
Input parameters: None
Return value: int (dice value)

**11. check_snakesladders():**
This function reads positions of snakes and ladders from file ‘snakesladders.dat’. It compares player’s position with the initial position of the ladder or snake and respective value of the player’s position changes if the value matches.
Input parameters: None
Return value: int (0 or 1)

**13. locate(int, int):**
This function is used to set the cursor position on the different locations of the screen. It takes two arguments and sets the cursor position according to the arguments.
Input parameters: int (x value), int (y value)
Return value: void

**14. display_dicedata:**
This function prints the value of dice roll after each roll, each player’s dice roll and position in loop. This functionality is embedded in main_game() function.
Input parameters: None
Return value: int (0 or 1)

**15. save_game():**
This function is called when user wants to save the game. The player can provide his own password to protect the game from other users. get_password() function is called from this function to get the password from the user. After getting the password, the name of game, the name of players, and the value of the player is stored in a file named players.dat.
Input parameters: None
Return value: void

**16. get_password(char):**
This function is called from save_game() and the load_game() functions. In this function, an address is passed as argument and entered password from user is returned for the pointer. The asterisks are printed in place of the character to avoid the identification.
Input parameters: char (address)
Return value: int (0 or 1)

### Main menu:
There will be a menu for the user to opt for various options. The flow chart below will show the working of the menu page.
![Main_Menu](https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders/blob/master/Images/Main_Menu.png) 

### Starting new game:
The flow chart below defines the starting of a game i.e. the working of start_game() function. It is a simple version of a player wishing to start a new game.
![New_game](https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders/blob/master/Images/New_game.png)

### Rolling a dice: 
This flow chart defines the functioning of a dice, which a player rolls out to get their turn and move forward in the game.
For first turn, the following flow chart describes the flow when a user rolls a dice for the first time. move_cursor() and roll_dice() will contain conditions for special dice rolls required for first and last turns. 
![Roll_Dice](https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders/blob/master/Images/Roll_Dice.png)

### Main game functioning:
The flow chart below defines how the rules are applied for a particular player and how a game of snakes and ladders is played by the player. Basically, the flow of rules is carried out in the diagram. 
![Game_function](https://github.com/dikshasaini11/Group_E_Snakes_and_Ladders/blob/master/Images/Game_function.png)




