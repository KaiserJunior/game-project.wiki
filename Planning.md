Planning:  

**Variables** 

ballSize, paddle(s)Xpos, paddle(s)Width & Height(Const) 

playerXspeed, playerYspeed, ballXspeed, ballYspeed

startingPos = true// this is to make sure the ball starts at the same place everytime
playerScore // this is to record the player's score
aiScore// this is to record the ai's score
gameRun = true // this is for running game and game over 
difficulty=''//prompt to set the difficulty of the game
userName=''//username prompt for display

balls = []//array of the balls
***
 

**Array** 

balls (old multiple objects for ball info)

Object  

ball

ball variables 

 
ball.xPos, ball.yPos, ball.size, ball.xSpeed, ball.ySpeed. 
 


**Events** 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 
***
 

**Functions**  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 
// if gameRun is false then display endgame screen 

 
ballMove // if keypressed == true (eg left_key) 
Then change paddleXpos by paddleXspeed 

// same applies for vertical movement by paddleYpos and paddleYspeed changes needed 

makeBalls//creates the ball in the array

drawBalls// for each loop draw the ball using the colorRect
 
colorRect 
// draws rectangle gets x,y,w,h, color  

drawText
// draws the text for the score

colortext
// draws the 'GAME OVER' screen

MoveBalls
//the ball movement and collision for the ball in the array

paddleAimove
//if is paddleypos greater than the ballypos paddleypos -= paddleyspeed

//if the ballypos is greater than he paddleypos plus the paddle height minus the ballsize paddleypos += paddleyspeed


paddleplayermove
//if the person presses the up arrow move the paddle up

//if the person presses the down arrow move the paddle down
***
