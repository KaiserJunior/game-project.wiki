Planning:  

Variables=  

ballSize, paddle(s)Xpos, paddle(s)Width & Height(Const) 

playerXspeed, playerYspeed, ballXspeed, ballYspeed

startingPos = true// this is to make sure the ball starts at the same place everytime
playerScore // this is to record the player's score
aiScore// this is to record the ai's score
gameRun = true // this is for running game and game over 

 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 
// if gameRun is false then display endgame score and username 

 
ballMove 

// if keypressed == true (eg left_key) 
Then change paddleXpos by paddleXspeed 

// same applies for vertical movement by paddleYpos and paddleYspeed changes needed 

 


colorRect 
// draws rectangle gets x,y,w,h, color  

drawText
// draws the text for the score

colortext
// draws the 'GAME OVER' screen