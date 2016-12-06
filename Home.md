Welcome to the Space-Invaders wiki!

#Space Invaders 
## What is it?
>Space Invaders is an arcade video game created by Tomohiro Nishikado and released in 1978. It was originally manufactured and sold by Taito in Japan, and was later licensed for production in the United States by the Midway division of Bally.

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

## How is it Implemented 
We commented a lot of the code in order to help explain what sections do what. All of the inputs, outputs, wires, and regs have comments saying what their purpose are.

 

## Problems
We struggled implementing both of the peripherals The PS/2 Keyboard and the VGA cable were new to us, and we had never worked with them before. Also creating interaction between two different objects was challenging.

* The Keyboard was much easier because we simply had to figure out the variables for every key, which we found online. After that we simply implemented it using Verilog. Another challenge along with this is that once a key is pushed the input stays active. We were able to figure out how to have the ship only move whenever the button was being pushed, by simply changing the code slightly, but in a way we did not expect.

* Using the VGA cord to connect the DE2 board to a monitor was much more difficult. First we had to understand how a VGA worked, then we had to understand how things are drawn on the monitor. Once we understood how the pixels on the monitor were counted and drawn we were better able to reverse-engineer the code we found online. This code gave a basis that we could change and grow in order to create what we wanted on the screen.

* Another difficult task was creating the collision with the bullet and the aliens. Both the aliens and the bullet are moving at the same time, so we had to get very specific as to the dimensions and coordinates of when to detect a collision. The things we found from other teams was to general and did not properly work with our game, so we had to create new, more descriptive if statements.

##The Game
We created a modified version of space invaders. The "Aliens" are different sized blocks, but still move in unison. There are 15 aliens, the closer ones are bigger than the ones in the back. Every time they move down a row they increase in speed, making it more difficult. The spaceship is on the bottom and can only shoot one bullet at a time. Once the bullet hits an alien or reaches the top, you can shoot again. If you are able to kill all of the aliens in time then a blue 'W' appears on the screen. If you are not able to then a red 'L' appears on the screen. At this point you have to hit the button in order to reset the game and start over again. It was much more difficult to create the game (implementing the VGA and keyboard), so we were not able to add all of the extras that we wanted, but we did successfully create the game. Breaking the game up into little sections and working on it piece by piece and then combining it into one was very helpful towards our success. 
##### Controls
* Left arrow: Move left
* Right arrow: Move right
* Spacebar: Shoot bullet
* Button: Reset game


###Citations
* We used this website as a guide to creating the format of the game. We reverse-engineered the code for the VGA in order to understand it and implement it for our game.
http://www.instructables.com/id/Snake-on-an-FPGA-Verilog/ 

* We used this to learn about using the keyboard and the VGA.
http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.html 