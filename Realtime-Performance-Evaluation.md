Signapse has a soft real-time requirement, in that for a smoother output framerate at the GUI, the system is more intuitive, educational and easy to use. We put a lower bound on output framerate of the video processing pipeline at 15fps. 

A challenge emerges when consideration is given to the neural network execution latency for processing a single `Scene`. On a desktop, Ubuntu machine with moderate specs, execution latency is around 80ms and on RPi this increases to 660ms. In both cases, the throughput would not satisfy our requirement of 15fps. To remedy this and ensure a consistent experience across hardware platforms, some adjustments to the video processing pipeline are included. 

(Describe SceneLinkScheduler)