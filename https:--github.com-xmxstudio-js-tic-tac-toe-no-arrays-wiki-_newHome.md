# Javascript Tic-Tac-Toe without using arrays.

***
## Another TTT Game... Why?

I just wanted to show that commonly held ideas of how things should be done aren't always the only way. Most people would use a multidimensional array such that you end up with something like board[0][0] is the top left spot and board[3][3] is the bottom right.  

My version treats the 3x3 grid into a single string of named spots so that:

** 1 | 2 | 3  **  
**---+---+---  **  
**4 | 5 | 6  **  
**---+---+---  **  
**7 | 8 | 9  **  
  
becomes  
  
**123456789**  
  
This way, you can EASILY check for a game winning move without having to do any sort of math. Since the board is a string you can simply perform some basic regex to determine if a winning pattern was found.
 
For example:

** X | 2 | O  **  
**---+---+---  **  
 **O | X | 6  **  
**---+---+---  **  
 **X | O | X  **  
  
becomes  
  
**X2OOX6XOX**  
  
which can then can be checked for a win using regex to look for_ /X...X...X/_
  
Each of the regex's neccessary were placed into an array called winningPatterns and are as follows.   

* top row   /(X|O)\1{2}.{6}/   
* middle row  /.{3}(X|O)\1{2}.{3}/  
* bottom row  /.{6}(X|O)\1{2}/  
* top left to bottom right  /(X|O).{3}\1.{3}\1/  
* bottom left to top right  /.{2}(X|O)(.\1){2}/  
* left column  /(X|O)..\1..\1../  
* middle column  /.(X|O)..\1..\1/  
* right column  /..(X|O)..\1..\1/  

  

## Installation

There is no installation. Simply extract the downloaded zip file or git clone the repo to a folder


## Running The Game

This can be done by using node. Simply type node index.js to start the game.