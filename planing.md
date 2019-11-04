Variables  

playerXpos, playerSize(Const) 

playerXspeed 

 

gameRun = true // this is for running game and game over 

 

Array  

Boxs (old muliple objects for box info) 

 

Object  

Box 

Box variables 

 

BOXXpos, 

BoxSize,BoxXspeed 

,BoxYspeed 

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs till palyer dies
//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg space_key) 

Then change playerXpos 

// same applies for veritcal movement by playerxpos and player velo changes as gravity

 

makebox

// get all box variables 

// create box that holds variables 

// push box object into box array 

  

drawBox 

//forEach loop through enemies array and draw using colorRect function 

 

moveBox  

//forEach loop through Box array moving changing x pos 

// if enemy is out of left edge of canvas then move right and move across the screen again  

// if touching player 3 times then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  