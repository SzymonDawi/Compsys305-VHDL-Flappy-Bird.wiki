## High level block diagram
![BlockDiagram](https://user-images.githubusercontent.com/20148199/66972347-e0739800-f0f0-11e9-8803-5694e4042902.png)

**Mouse[2]:** Takes user input from the mouse and converts it into signals that the device understands.

**LFSR:** Generates a random number which is used to select the next obstacle to place in the scene.

**Obstacle generation:** Takes the random number and creates pipes and energy power ups. There are only two pipes created, when they get to the left side of the screen they are reset to the right side and a new gap position is generated. There is always one energy power up on screen, it either gets to the end and resets or the player hits it and resets.

**Char ROM[2]:** Stores pixel information of all characters. Only accessed by ‘char disp’.

**Word display:** Depending on the state, this block places the characters in the right position. Outputs to the VGA sync, if the current pixel is part of a char.

**Game:** Computes the location of where to render objects each frame and the logic of interactions between them.

**7 seg display:** Receives the score from the current playthrough, decodes it, and displays it on the 7 segment display.

**VGA sync[2]:** Aligns and assigns the correct pixels and colours to the monitor for each frame.

**PLL:** Divides the 50MHz clock signal into the required 25.2MHz required by the monitor.

## FSM

![305FSM](https://user-images.githubusercontent.com/20148199/66972614-9dfe8b00-f0f1-11e9-8c47-f4e6d531d04f.png)

The FSM has four states; 00,01,10,11. These represent the menu, game, dead, and paused state. This implementation of the FSM is used to track what the game behaviour should be. It selects what text overlay appears on the display, and when to allow the player to control the bird. The FSM is also responsible for setting the reset signal. For the code to function properly it needs to be informed on which state it is in. 
