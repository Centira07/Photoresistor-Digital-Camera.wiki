## Setup
We set up our photoresistors in a grid using a PCB board pictured below. These photoresistors are then soldered to the PCB board to keep them attached. Each of these photoresistor will be connected to a multiplexer in order to get each value from the photoresistors and connect them to the limited number of analog pins. Using the MEGA board, we are able to use more analog pins to take in values and allow us to add more photoresistors.

![IMG-4744](https://user-images.githubusercontent.com/123511269/234743028-7caa99fa-6456-4588-91ae-00b67c730c1f.jpg)

Somewhat explained above and in the circuit diagram section of this wiki each photoresistor is connected to a multiplexer in our circuit. To go more into depth about this connection our grid of multiplexers is a 8 x 12 grid. This meaning that each separate row of 8 photoresistors will be connected to a different multiplexer totaling to 12 multiplexers. Each multiplexer will have a single output that is connected to an analog in on the Mega board. These outputs will cycle through each of the inputs connected to the multiplexer based on the values of s0, s1, and s2. 

## Testing
We first started our testing by determining if and how each multiplexer works which led to us figuring out where our input pins were on our multiplexers seen in the picture in the circuit diagram section of the wiki. After testing our multiplexer, we connected our photoresistors to each multiplexor only testing each row of 8 at a time to better find any errors.

## Full Demo