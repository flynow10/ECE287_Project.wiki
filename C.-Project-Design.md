
# 1: VGA Controller
## 1.1: General Design
The general design of the VGA controller uses two frame buffers controlled by a master. The controller takes a memory address and 32-bit data as input and will store the data at that address in the master buffer. The input data consists of 4 bytes. the first byte (starting at bit-32) contains an ASCII code. The other three bytes contain red, green, and blue color values in that order.

Each frame, one of the two frame buffers outputs its contents to the display, and the other frame buffer writes the current contents of the master buffer to itself. After each buffer finishes its task, their functions swap. The addition of the master buffer allows asynchronous writing, as the switching of the two frame buffers does not affect the master buffer's function. This also simplifies interactions between the VGA controller and processor.

When data is read from the frame buffer, it is decoded into pixel data using an ASCII bitmap stored in a ROM. The pixel data is then sent to the VGA driver, which implements proper VGA timings and sends output signals to the monitor. 

## 1.2: File Functions
### 1.2.1: vga_driver.v
The vga_driver module is what drives and times the signals to the VGA port on the FPGA. The module consists of two finite state machines, one that controls horizontal timing and synchronization, and one that controls vertical timing and synchronization. Each FSM has four states: Display, Front Porch, Sync, and Back Porch. They are clocked by a 25MHz clock from the clock_divider module. The horizontal states are controlled by a counter that iterates every clock cycle. The vertical states use a similar counter that iterates every full cycle of the horizontal states. It uses standard timings for a 640x480@60Hz display output (seen near the top of the module), with the horizontal timings in clock cycles and the vertical timings in number of lines (see more information on timings here: http://www.tinyvga.com/vga-timing/640x480@60Hz).

Each state determines which signals are sent to the VGA port to remain synchronized with the monitor:

Blank signal - Active low, forces the RGB color inputs to zero.
Sync signal - Active low, two signals: hsync and vsync that indicate the beginning of horizontal lines and entire frames respectively.

- Display
    - Sync = 1
    - Blank = 1
- Front Porch
    - Sync = 1
    - Blank = 0
- Sync
    - Sync = 0
    - Blank = 0
- Back Porch
    - Sync = 1
    - Blank = 0

The driver functions such that the monitor outputs an image while both FSMs are in the display state.

The driver also outputs a few useful control signals:
- x - The horizontal position of the pixel being displayed
- y - the vertical position of the pixel being displayed
- disp_done - pulses high when a full frame has been displayed.
### 1.2.2: double_buffer.v
The double_buffer module contains the logic that drives the two frame buffers used to send a smooth picture output to the monitor. Each frame buffer is a single port RAM module with 4800 words and a word width of 32 bits. The first byte of each word is an ASCII code, the second is the red color value, the third is the blue color value, and the fourth is the green color value. A finite state machine controls the inputs and outputs of each buffer. The buffer connected to the display is read-only and cannot be modified until the buffers are switched. The other buffer is connected to the modules inputs and can be written to by other modules. The FSM maintains this state until the switch_buffer signal goes high, in which case the two buffers will swap their function (the write buffer becomes the display buffer, and vice versa). 
### 1.2.3: clock_divider.v
The clock_divider module is a simple function that takes a clock signal as input, and outputs a clock signal with half of the original clock's frequency.
### 1.2.4: vga_controller.v
The vga_controller module serves as an interface between the double_buffer and the vga_driver. It contains a few logical implementations:

1. ROM initialization
2. combinational ASCII decoder
3. buffer switching FSM

The Char_ROM a 1024-word 32-bit word width ROM that contains encodings for standard ASCII characters. Each character is 8x8 pixels, where the top left corner of each character is at (0,0), and the bottom right corner is (7,7). to retrieve a specific pixel, the memory address is equal to the ASCII character value multiplied by 8 plus the pixels y-value. After the data is returned from the ROM, shift it right by the pixels x-value:

For example, the character 'A' is encoded as follows:
```
    (address) => (hexadecimal data) => (binary data) => (visualization)

    0x208 => 0x0C => 0000 1100 => ..XX....
    0x209 => 0x1E => 0001 1110 => .XXXX...
    0x20A => 0x33 => 0011 0011 => XX..XX..
    0x20B => 0x33 => 0011 0011 => XX..XX..
    0x20C => 0x3F => 0011 1111 => xxxxxx..
    0x20D => 0x33 => 0011 0011 => XX..XX..
    0x20E => 0x33 => 0011 0011 => XX..XX..
    0x20F => 0x00 => 0000 0000 => ........
```
right shifting the first line of 'A' to retrieve a pixel:
```
                         . . X X . . . .
                         | | | | | | | |
    (0x0C >> 0) & 1 == 0-+ | | | | | | |
    (0x0C >> 1) & 1 == 0---+ | | | | | |
    (0x0C >> 2) & 1 == 1-----+ | | | | |
    (0x0C >> 3) & 1 == 1-------+ | | | |
    (0x0C >> 4) & 1 == 0---------+ | | |
    (0x0C >> 5) & 1 == 0-----------+ | |
    (0x0C >> 6) & 1 == 0-------------+ |
    (0x0C >> 7) & 1 == 0---------------+
```
The combinational ASCII decoder performs the above function. The x and y coordinates from the vga_driver are used to index into the display buffer (see double_buffer.v). The ASCII code from the first byte of the display buffer is then used in combination with the x and y coordinates to retrieve the proper pixel from the Char_ROM and send it to the vga_driver. There is a time delay to access the RAM, which is accounted for both in the logic and by automatic correction in the monitor. 

The final piece of code in the vga_controller is the FSM to control the switching of the frame buffers. It takes in two signals: the disp_done signal from the vga_driver and a vga_write_done signal from a higher-level module. It's purpose is to sync the switching of the frame buffers with the vertical blanking period of the diplay driver so that the switch is unnoticeable. when both signals are active, it pulses the switch_buffer signal, then waits for 16 clock cycles. This delay period gives adequate time for the disp_done and vga_write_done to go low to prevent the frame buffer from switching multiple times.

### 1.2.5: ascii_master_controller.v
The ascii_master_controller is the top-level module for the full VGA controller. Its primary purpose is to implement a third buffer, the master buffer, that can be accessed without synchronizing timings with the frame buffer and vga_driver. the master buffer itself is a dual port RAM with the same properties as the frame buffers (4800 32-bit words: ASCII, red, green, blue). A finite state machine within the module will detect when the frame buffers are switched, then write the contents of the master buffer to the write buffer. Once it is done writing, it will set the vga_write_done signal to high, which signals that the frame buffer can safely switch. After the buffer switches, the vga_write_done signal will go low, and the cycle will repeat.

The dual-port nature of the master buffer enables simultaneous reads and writes, so a character can be written to the master buffer asynchronously, as it will be transferred to the frame buffer during the next write cycle.

# 2: RISC-V Processor
## 2.1: General Design
## 2.2: File Functions
### 2.2.1: RISC_V.v
### 2.2.2: instruction_decoder.v
### 2.2.3: register_file.v
### 2.2.4: ALU.v
### 2.2.5: 
