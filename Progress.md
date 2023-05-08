This page describes the process that was needed to complete this project including soldering the photoresistors to a PCB board, the circuit setup, the photoresistor setup, the project testing and finally the final product. 

## Setup
We set up our photoresistors in a grid using a PCB board pictured below. These photoresistors are then soldered to the PCB board to keep them attached. Each of these photoresistor will be connected to a multiplexer in order to get each value from the photoresistors and connect them to the limited number of analog pins. Using the MEGA board, we are able to use more analog pins to take in values and allow us to add more photoresistors.

![IMG-4744](https://user-images.githubusercontent.com/123511269/234743028-7caa99fa-6456-4588-91ae-00b67c730c1f.jpg)

Somewhat explained above and in the circuit diagram section of this wiki each photoresistor is connected to a multiplexer in our circuit. To go more into depth about this connection our grid of multiplexers is a 8 x 12 grid. This meaning that each separate row of 8 photoresistors will be connected to a different multiplexer totaling to 12 multiplexers. Each multiplexer will have a single output that is connected to an analog in on the Mega board. These outputs will cycle through each of the inputs connected to the multiplexer based on the values of s0, s1, and s2. 

![IMG-4758](https://user-images.githubusercontent.com/123511269/235951979-c151443c-1e4c-4757-aeb6-8eb49004a092.jpg)

Pictured below is how each photoresistor is connected to the circuit itself. Each photoresistor is connected to the voltage source of 5v across the circuit and to one of the 12 multiplexers.

![IMG-4760](https://user-images.githubusercontent.com/123511269/235952240-000b00e5-c227-49f2-aa80-4d0b6ec649be.jpg)


## Testing
We first started our testing by determining if and how each multiplexer works which led to us figuring out where our input pins were on our multiplexers seen in the picture in the circuit diagram section of the wiki. After testing our multiplexer, we connected our photoresistors to each multiplexor only testing each row of 8 at a time to better find any errors. Shown below is a video of testing the camera when a light is shined upon it resulting in the picture seen.

https://user-images.githubusercontent.com/123511269/235951565-98c45d82-977b-4a0f-a621-5eda16840811.MOV

The next step to our testing is testing how different shapes are seen in the picture. The below videos show how each shape will show up on the camera under the light. For these videos a simple camera flashlight was used and the shapes were placed against the photoresistors.

https://user-images.githubusercontent.com/123511269/236239387-31f98711-eda5-4d17-9d73-ba3644e4c3cc.MOV

https://user-images.githubusercontent.com/123511269/236239365-86f306bc-d803-4fc1-8a0b-0e2b0f330c14.MOV

https://user-images.githubusercontent.com/123511269/236239313-d0f9356e-75c3-4928-9cbd-cd6c20c2871b.MOV

After testing the picture, a button is implemented seen in the picture and videos below. The button will make it so the photoresistor values are continuously being accounted for but instead only is listed once when the button is pressed. In the videos instead of a phone flashlight a normal flashlight is used to achieve a brighter light.

Implementation of button: https://youtube.com/shorts/NpxeW6tf2As?feature=share

https://user-images.githubusercontent.com/123511269/236582294-bd4c379b-229d-4780-a6c4-71ecbba0cad5.MOV

https://user-images.githubusercontent.com/123511269/236582403-9c6c509b-c998-4d3b-a718-262290460b62.MOV
## Full Demo
The video below shows the completed project. In the video a flashlight is shined upon a cardboard outline of a circle. The photoresistors then pick up the light from the flashlight and the shadow of the circle. The python code is then run first and the button is pressed to take the picture. After the python code is ran the picture is saved as a .png file to the computer.

Final Product: https://youtu.be/B0JYBfljwwk