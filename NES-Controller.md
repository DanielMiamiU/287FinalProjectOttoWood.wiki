# nes_controller
The code that was used in our project was created by another github user, the link to his project is at the bottom of the home page.

![image](https://user-images.githubusercontent.com/119625865/206560135-32fb1f03-ca44-418c-8158-9d414478c257.png)

This is a diagram of the pin outputs for the NES controller port. We found the functionality of these ports and hardwired them to a breadboard. We then connected the breadboard to the J15 Expansion Header on the ALTERA DE2-115 FPGA board, and used those pins as inputs for our top module, and our module ButtonCheck.

![](https://user-images.githubusercontent.com/119625865/206575134-c5135cf1-950a-4e4d-a991-5e59bb2337a1.jpeg)
<img src="https://camo.githubusercontent.com/..." data-canonical-src="https://gyazo.com/eb5c5741b6a9a16c692170a41a49c858.png" width="200" height="400" />

## 
This module was designed in a way to accept input from the NES controller to the FPGA, to produce outputs from the FPGA to the NES controller, and finally to output the current states of the NES controller buttons, so they can be usable information in other modules, such as our ButtonCheck module.
the finite state machine for this module is essentially a repeating algorithm to declare when a certain button is being used. For enabling the latch of any button in use; the FSM first sets the latch high for the appropriate button, sets a wait time of 12 us(0.012 milliseconds), sets the latch back to low indicating the button is no longer being pressed, and finally sets that button back to its wait state, ready to be used again at any time.


Image of NES controller port - https://psmay.com/2011/10/18/the-game-controller-port-deconstructed/ 