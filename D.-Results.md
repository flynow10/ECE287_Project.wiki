# 1. Functioning VGA Controller 
## 1.1 Summary
Our final deliverable includes a functioning VGA controller that implements the commonly used double buffering technique to smoothly display frames. It makes use of common ASCII codes to increase the display resolution beyond what is usually possible with on-chip memory, resulting in a display of 80x60 characters, with a resolution of 640x480@60Hz. 

## 1.2 Potential Improvements
While this design is small and fast, a number of improvements could be made. A controller capable of rendering usual graphics (rather than just ASCII characters) would be more versatile. Additionally, for this use case, a double buffer is likely not necessary. The master buffer could output directly to the VGA driver and there would be very little difference in performance, since the two-port nature of the buffer means that asynchronous writing of characters is still possible.

The controller provides a solid foundation for a more complex graphics engine, but the implementation of only ascii graphics and a master buffer renders some of its functionality obselete.