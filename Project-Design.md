
# 1: VGA Controller
## 1.1: General Design
## 1.2: File Functions
### 1.2.1: ascii_master_controller.v
### 1.2.2: vga_controller.v
### 1.2.3: clock_divider.v
### 1.2.4: double_buffer.v
### 1.2.5: vga_driver.v
The vga_driver module is what drives and times the signals to the VGA port on the FPGA. The module consists of two finite state machines, one that controls horizontal timing and synchronization, and one that controls vertical timing and synchronization. Each FSM has four states: Display, Front Porch, Sync, and Back Porch. They are clocked by a 25MHz clock from the clock_divider module. The horizontal states are controlled by a counter that iterates every clock cycle. The vertical states use a similar counter that iterates every full cycle of the horizontal states. It uses standard timings for a 640x480@60Hz display output (seen near the top of the module), with the horizontal timings in clock cycles and the vertical timings in number of lines (see more information on timings here: http://www.tinyvga.com/vga-timing/640x480@60Hz).

Each state determines which signals are sent to the VGA port to remain synchronized with the monitor:
1. Display
    - Sync = 1
    - Black = 1
2. Front Porch
    - Test
    - Test
3. Sync
    - Test
    - Test
4. Back Porch
    - Test
    - Test


