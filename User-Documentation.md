# Welcome to the Documentation!

This wiki contains various information on our Tic-Tac-Toe project. Users should expect an explanation of how to set up the game, how to read the board, how to make a move, what kind of inputs are allowed, how to play the game again, and the flow of the game itself.

There will also be logging information displayed so that we (the developers) can fix bugs and find errors in production. An explanation of how to find this information is given as well.

## First Thing's First

Before we start, make sure that you have read the README file and have all the prerequisites ready. In case you have not done that yet, please follow this guide: https://github.com/swozzy/tic-tac-toe/blob/main/README.md

## Expected Inputs
* For **yes/no** questions, a user can answer in a variety of different ways. _Answers are not case-sensitive and white-space is ignored._ Inputs should be one of the following: 
    * **YES**: "yes" "ye" "y" "ya" "yea" "yeah" "yup"
    * **NO**: "no" "n" "na" "nah" "nop" "nope"
    * An error is thrown and the user is asked to input a valid answer if the user's response does not match any of the above keywords
* Entering the **player's names**:
    * Any and all inputs are allowed _so long as the player's name does not consist of nothing but white-spaces_
    * Entering white spaces with no other text, numbers, or special characters will warn the player that nothing was entered and to try again
* A variety of characters can be entered when **choosing a symbol**. _Spaces are once again ignored_:
    * Choosing **X**: "x" "X"
    * Choosing **O**: "o" "O" "0"
* When beginning the game, an empty game board is printed. A user is expected to **choose an index** and make place their symbol in a free spot:
    * A user enters a number (1-9). That number corresponds to a space on the board. In order to successfully place their symbol, that index must be empty
    * Players cannot override their opponent's symbols, so entering the index of a taken spot will warn the player that the spot is taken and to choose another one. Users can tell if a spot is taken by seeing an "X" or an "O" in place of that spot's index
    * A non-numerical input or an input with spaces will also throw an error, though now our program tells the user to enter a number (1-9) that corresponds to an empty index

## Flow of the Game
1. After running main.py, the user will be asked if they would like to hear the rules of the game. 
**_For help running main.py, please see the relevant section in the README: https://github.com/swozzy/tic-tac-toe/blob/main/README.md_**
    * Answering **yes** will guide the player through the rules of tic-tac-toe. In addition to explaining the rules of the game, this introduction shows the user how to select a spot in the game board and what is not allowed. 
There also four boards that are printed for reference: an empty board, a board mid-game, a game in which a player won, and a game in which players tied.
    * Answering **no** will skip the above step.
2. The two players are asked to input their names. Names must consist of at least one non-white-space character.
    * _Player 1_ is asked to input their name.
    * _Player 2_ is asked to input their name. 
3. A player is chosen at random to go first.
    * The console will print a message saying who will go first and who will go second.
4. The player chosen to go first will be asked to pick their symbol first.
    * If the first player chooses to be **X**, then the second player will be **O**
    * If the first player chooses to be **O**, then the second player will be **X**
    * The consoles will print a message confirming the two players' symbols
5. Now, the game begins! An empty grid is printed with indexes in which a player can put their respective symbol. An updated board with the index a player has chosen will also be printed after each player makes a move.
    * The player chosen to go first will pick a spot first. This means entering a number (1-9) of a spot that has not been taken yet
    * The second player will do the same
6. The two players will keep taking turns (and the board will keep getting printed) until one of them wins or the game is tied. Please see the "Win Conditions" section for what this means.
    * If one of the players **WINS**: a "congratulations" message is printed along with the winner's name
    * If the game ends in a **TIE**: a "game-ended-in-a-tie" message is printed
7. The users are asked if they would like to play again
    * Answering **yes** will restart the game from step 1. This means that players' choice of symbols, order in which they play, and their names will be overwritten
    * Answering **no** will make the program thank the players for playing and will terminate

## Ending the Game
* By the time the entire 3x3 grid is filled a player should have won (and consequently, the other would have lost). If there are no more empty spaces in the grid and a player has not yet won then the game ends in a tie.
* Users are expected to complete the entire game. They cannot quit mid-game unless they ```keyboard-interrupt``` the game or close the program.
* In order to win, a player is expected to fill either an entire row, column, or a diagonal line with their chosen symbol. Below is a table demonstrating possible ways to win.

| Way to Win  | Possible Indexes  | "  | "  |
| ------------- | ------------- | ------------- | ------------- |
| Row  | 1 2 3  | 4 5 6  | 7 8 9  |
| Column  | 1 4 7  | 2 5 8  | 3 6 9  |
| Diagonal  | 3 5 7  | 1 5 9  | -----  |

## Logging Information
Information regarding what happened in a game is played is logged in the game_log.log file under the methods and classes folder. Feel free to use a text editor of your choosing to view this file. The time, date, level of the log, and details are all recorded. 

There are a few points at which this happens:
* When the game starts for the very first time
    * This does not include subsequent plays after the first game is done
* When both players finish entering their names
* When players choose their symbols
* When the game ends
    * The logger records a tie if the game ended in a tie
    * Or it will record the winner's name if that is the case