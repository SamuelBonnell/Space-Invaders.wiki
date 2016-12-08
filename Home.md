Welcome to the Space-Invaders wiki!

#Space Invaders 
## What is it?
>Space Invaders is an arcade video game created by Tomohiro Nishikado and released in 1978. It was originally manufactured and sold by Taito in Japan, and was later licensed for production in the United States by the Midway division of Bally.![Picture of Original Space Invaders](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=0ahUKEwjBmJzX1OXQAhWGhVQKHeKzA3oQjRwIBw&url=http%3A%2F%2Fwww.thewrap.com%2Fakiva-goldsman-to-produce-space-invaders-for-warner-bros-exclusive%2F&psig=AFQjCNGmp4H9tCzIITgNtbMko-QqFt3mQw&ust=1481322994639090)
It is a spaceship that shoots a group of Aliens slowly moving towards it. The Aliens progressively speed up and occasionally and randomly shoot back at the spaceship. The ship starts the game off with barriers protecting it, but they are destructible. There is a UFO that randomly flies across the top of the screen and if hit then the ship is awarded bonus points. It is an arcade style of game so it is pretty repetitive, but gets increasingly difficult and is about getting the high score.

### Project Goals
* Understand and Implement VGA (Completed) 
* Understand how to connect and receive and use PS/2 keyboard inputs (Completed) 
* Create movement of spaceship and aliens (Completed) 
* Fire bullets and have them collide with the aliens (Completed)
* Detect when the aliens reach the bottom (Completed)


#### Stretch Goals/Future Additions
* Points and storage of high scores (DNF)
* Defensive blocks including partial destruction (DNF)
* Win state and lose state (Completed)
* UFO for bonus points (DNF)
* Aliens speed up as they move down the screen (Completed)
* Aliens shoot back at the ship (DNF)


##The Game
We created a modified version of space invaders. The "Aliens" are different sized blocks, but still move in unison. There are 15 aliens, the closer ones are bigger than the ones in the back. Every time they move down a row they increase in speed, making it more difficult. The spaceship is on the bottom and can only shoot one bullet at a time. Once the bullet hits an alien or reaches the top, you can shoot again. If you are able to kill all of the aliens in time then a blue 'W' appears on the screen. If you are not able to then a red 'L' appears on the screen. At this point you have to hit the button in order to reset the game and start over again. It was much more difficult to create the game (implementing the VGA and keyboard), so we were not able to add all of the extras that we wanted, but we did successfully create the game. Breaking the game up into little sections and working on it piece by piece and then combining it into one was very helpful towards our success. 
##### Controls
* Left arrow: Move left
* Right arrow: Move right
* Spacebar: Shoot bullet
* Button: Reset game

## How is it Implemented 
We used combinational and sequential code, multiple modules, verilog for the VGA, verilog for the keyboard, and finite state machines to create this game. A FPGA board, a PS/2 keyboard, a monitor, and a VGA cord are required to play this game. We commented all of the code in order to help explain what sections do what. All of the inputs, outputs, wires, and regs have comments saying what their purpose is. Throughout all of the code there are comments saying what the always blocks do, what is being assigned to what, and basically a step by step walkthrough of what is happening. Just follow the comments in order to understand what is happening. An understanding of the VGA and Keyboard could be helpful, both of which can be learned in the citations below.
###Citations
* We used this website as a guide to creating the format of the game. We reverse-engineered the code for the VGA in order to understand it and implement it for our game. We structured most of our game off of the code and methods we learned from this website.
http://www.instructables.com/id/Snake-on-an-FPGA-Verilog/ 

* We used this to learn about using the keyboard and the VGA.
http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.html

* A description of the VGA and how it can be used to create a game and write images on the monitor.
http://fpga4fun.com/PongGame.html  

* Used some of Isaac's code as a base to fix a glitch we had with our keyboard. Our code would sometimes become out of sync with the FPGA's clock, so it would stop working. We used his code to fix this issue.