![image](https://user-images.githubusercontent.com/119625865/206313205-c54c1ab6-8589-4b6d-98ae-9a4f0d2c02c1.png)

# Introduction
NES Bop It - By Daniel Wood and Nicholas Otto

A modern remake of a childhood classic, this project is a Verilog rebuild of the handheld game  bop it. This project uses implementation of Verilog to build the internals of the game on an ALTERA DE2-115 FPGA board and uses a Nintendo Entertainment system (NES) controller for user input needed to play the game.

# The Problem
For this project, we were assigned to propose and build any project of our choosing. We decided to design and create a game that could be easily understood and played by any individual. The game that we landed on was Bop It. We designed our game with a timer and a random number generator as the primary components for making the game run. When the timer begins, the random number generator begins its algorithm to produce a pseudorandom number to decide the required input. The user then provides an input on the NES controller, that user input is then compared to the random number, and it is decided if the user pressed the correct button, or an incorrect button. The timer continues to run for 30 seconds and keeps count of how many inputs the user got correct. The users score, the remaining time on the timer, and the requested input(based on the pseudorandom number generator), are all displayed on the FPGA boards 7-segment display throughout the duration of the game. In a normal game of Bop It, everything is contained inside of the toys housing, including any internals that calculate and return; score, inputs, game mode (in newer versions), as well as any other aspects the game requires to function properly. In our rebuild of this design, there is no complete housing for the game, so our code used to build the logic functions of the game are still in their individual raw files, and therefore need to be connected to, and implemented using the ALTERA DE2-115 FPGA board. These are our most important modules, other modules are included in the project but not explained.
## project_top
This file in our project is the top module and the most important of all our modules. This module has a few main functions. The first, is that it holds our main finite state machine that allows our game to run. This finite state machine checks, and relies on certain outputs from other modules to determine what state the game is in, there for deciding the correct set of procedures for that point in time. This module also instantiates almost every other module in our project, gathering the information needed by our finite state machine.
## ButtonCheck
This file holds the module responsible for receiving and analyzing the user input provided by the NES controller. It has its own finite state machine for this. The module first gets the pseudorandom number from our prng.v file and holds it. The module then receives the input from the user and NES controller. The finite state machine has parameters to check what button was pressed, and compared that to the random value generated. If the user inputs the correct button, a "done" signal is produced to indicate a change in score. 
## prng
prng stands for Pseudorandom Number Generator. It's a shift register thats given an initial strand. That initial strand is then taken and randomized through a series of xor gates between the bits of the strand, and outputs the generated number. We designed our sift register for seven different possibilities, with each corresponding with a button on the NES controller.
## timer2
This module is the timer for our project. The game begins when the timer begins, and ends when the countdown reaches zero. Our timer uses the internal clock of the ALTERA DE2-115 FPGA board, and counts the clicks at 50 MHZ in order to countdown in real time.

# Video
Working project
https://www.youtube.com/shorts/txHs9r5lPds
# Conclusion
This project took us a about 35-40 hours to complete, including time spend in the lab writing code and testing our designs, as well as work outside of the lab designing the logic of our modules, and how they would work together. The most difficult part of this project was to instantiate all of our modules in the design we had planned. We had a total of 9 modules, and over fifty inputs and outputs. Towards the end of our work for the project, these variables became very difficult to keep track of, and caused us a lot of issues during testing. Some of these issues were...
* receiving inputs from the NES controller during certain states
* overriding score inputs from the Nes buttons debouncing
* receiving output from the pseudorandom number generator

We believe that with the proper skills, and more alloted time to invest in the project, there are multiple improvements that could be made, here are a few...
* Beginning the game by pressing the NES "start" button. Our build of the game required the use of a reset switch to begin the game, as well as control other factors. This reset switch was mapped onto the FPGA board, but it would be possible to have both a reset switch, as well as a start indicator switch. This is something we could have implemented into our design, but would have required extra time, as well as a few large changes to our code.
* Streamlining the output of the Pseudorandom Number Generator. Our design for the pseudorandom number generator was timed by the clk, so it was instantaneously and infinitely generating new numbers. At a moment, we would then set a wire equal to the output of our prng module to decide the desired button input. The issue with this is, at the rate these numbers were being generated, our seven segment display would sometimes jump from one desired input to another. We are not entirely sure why this happened, but we believe it has something to do with the way our buttons debounce.

Contained in this wiki page is a description of our project, as well as descriptions of specifically important modules that we built and used for our design. We hope this page was informative and helpful in understanding our build. The page following this one is dedicated to the NES controller itself, and how we used it.


# Citing borrowed and reused code
* prng.v was built to replicate the shift register used in exam three, but was modified for our specific purposes
* Cover image of NES controller - https://www.amazon.com/Official-Original-Nintendo-NES-Controller/dp/B01MSO1ZLS
* nes_controller.v - https://github.com/jconenna/Yoshis-Nightmare/blob/master/source/nes_controller.v
* debounce.v - https://github.com/FPGADude/Digital-Design/blob/main/FPGA%20Projects/VGA%20Projects/Pong%20pt1/debounce.v
   - code was slightly modified for this project