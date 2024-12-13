# 1. Functioning VGA Controller 
## 1.1 Summary
Our final deliverable includes a functioning VGA controller that implements the commonly used double buffering technique to smoothly display frames. It makes use of common ASCII codes to increase the display resolution beyond what is usually possible with on-chip memory, resulting in a display of 80x60 characters, with a resolution of 640x480@60Hz. 

## 1.2 Potential Improvements
While this design is small and fast, a number of improvements could be made. A controller capable of rendering usual graphics (rather than just ASCII characters) would be more versatile. Additionally, for this use case, a double buffer is likely not necessary. The master buffer could output directly to the VGA driver and there would be very little difference in performance, since the two-port nature of the buffer means that asynchronous writing of characters is still possible.

The controller provides a solid foundation for a more complex graphics engine, but the implementation of only ascii graphics and a master buffer renders some of its functionality obsolete.

# 2. Processor
## 2.1 Summary
Our final result is a working processor on the DE1-SOC FPGA which implements the 32 bit RISC-V specification. Using an external GCC compiler, we can convert simple C programs into RISC-V assembly which are loaded into memory using a .mif file. The processor runs on a 50MHz clock although each processor cycle takes more than one clock cycle. The processor can take input through the 4 key buttons on the FPGA board and can output ascii code through the vga controller described above.

## 2.2 Demonstration

We created three programs to demonstrate the capabilities of the processor and VGA controller.

### 2.2.1 Simple VGA Test

This simple program is meant to test the color capabilities of the VGA controller. It simply prints out a string of text and rotates the color values over time.

[Link to video](https://youtu.be/1jOvt4AsQi4)
[Link to code](https://github.com/flynow10/ECE287_Project/blob/main/fun-text/fun-text.c)

### 2.2.2 Fibonacci Sequence

This program calculates the fibonacci sequence printing it out to the screen one digit at a time. It was meant to test our input system and large number arithmetic.

[Link to video](https://youtu.be/Kc6Egap_E64)
[Link to code](https://github.com/flynow10/ECE287_Project/blob/main/fibonacci/fibonacci.c)

### 2.2.3 Chess

This program allows the user to play the game of chess. On each turn, the user can select a piece to move, then a where to move the piece. The program displays to the user each legal move when a piece is selected and only allows legal moves to be made. The program supports doubled first pawn moves, pins, win detection, and stalemate detection. For the purpose of this demonstration the special moves of en-passant and castling have not been included.

[Link to video](https://youtu.be/PMMimDwKOqU)
[Link to code](https://github.com/flynow10/ECE287_Project/blob/main/game/chess.c)

## 2.3 Potential Improvements

While this design works as a proof of concept, there are some flaws which keep it from being useful for as an actual computer. One problem is the speed, currently the processor takes between 7 and 12 clock cycles per instruction and without any sort of parallelized pipeline, this is incredibly slow. Another problem is the very rudimentary error handling. Currently the processor does not have any knowledge of the different sections of memory and so writing values to null pointer will override the instruction memory without throwing an error. Without proper time for testing and debugging there are some functions (such as malloc and free) which throw the processor into an unrecoverable state. For the demonstration, we simply avoided using these in favor of statically allocated and stack memory, but these would need to be fixed in order to move forward.