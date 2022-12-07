![image](https://user-images.githubusercontent.com/119625865/206313205-c54c1ab6-8589-4b6d-98ae-9a4f0d2c02c1.png)

# Introduction
NES Bop It - By Daniel Wood and Nicholas Otto

A modern remake of a childhood classic, this project is a Verilog rebuild of the handheld game  bop it. This project uses implementation of Verilog to build the internals of the game on an ALTERA DE2-115 FPGA board and uses a Nintendo Entertainment system (NES) controller for user input needed to play the game.

# The Problem
For this project, we were assigned to propose and build any project of our choosing. We decided to design and create a game that could be easily understood and played by any individual. The game that we landed on was Bop It. In a normal game of Bop It, everything is contained inside of the toys housing, including any internals that calculate and return; score, inputs, game mode (in newer versions), as well as any other aspects the game requires to function properly. In our rebuild of this design, there is no complete housing for the game, so our code used to build the logic functions of the game are still in their individual raw files, and are implemented using the ALTERA DE2-115 FPGA board. These are our most important modules.
## project_top
This file in our project is the top module and the most important of all our modules. This module has a few main functions. The first, is that it holds our main finite state machine that allows our game to run. This finite state machine checks, and relies on certain outputs from other modules to determine what state the game is in, there for deciding the correct set of procedures for that point in time. This module also instantiates almost every other module in our project, gathering the information needed by our finite state machine.

# Citing borrowed and reused code
*Cover image of NES controller-	https://www.amazon.com/Official-Original-Nintendo-NES-Controller/dp/B01MSO1ZLS