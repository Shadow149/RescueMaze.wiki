## Content Summary

In this tutorial we are covering: 
* Introduction to the simulation software and the field/robot
* Generate a first robot controller to navigate around a maze-like environment

## Download and installation

Please refer to [this page](https://github.com/Shadow149/RescueMaze/wiki/Downloading-&-Installing). 

## Example code demo

Before diving into the details of the platform, let's run the example code and have a quick play around with the interface to see how it all looks like when the robot is moving and performing tasks!

The complete sample code can be found either [here](https://github.com/Shadow149/RescueMaze/blob/master/player_controllers/ExamplePlayerController_updated.py) 
<!--- or in the `/player_controllers` file from the latest release.  --->

Throughout the tutorials we will be going through from the very basics to writing up this example code so you can try to write your own code to improve it. But let's first test it to see what it can do. 

### Running the sample code

1. Run the world.wbt file from /game/worlds/sampleworld.wbt, opening it in Webots.
2. Press the LOAD CONTROLLER button in the Competition Controller displayed on the left side of the screen, and select the sample code you just downloaded.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/panel.jpg" style="width:100%;")><\p>

When the program is loaded, the colour of the LOAD CONTROLLER button changes to orange.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/loaded.jpg" style="width:100%;")> <\p>

3. When you press the start button, the robot appears in the world and starts moving.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/play.jpg" style="width:100%;")> <\p>

4. To stop the robot temporarily, press the pause button.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/pause.jpg" style="width:100%;")> <\p>

5. If the robot is stuck, pressing the RELOCATE button will relocate the robot to the last reached checkpoint.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/relocate.jpg" style="width:100%;")> <\p>

6. Press the reset button to reset the loaded program and the game in progress.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/reset.jpg" style="width:100%;")> <\p>

### Manually move the robot where you want it to go

When you click on a robot in the simulation window, red, blue, and green arrows will appear. You can move the robot to any position by grabbing this arrow with the mouse. You can also hold shift and move the robot around freely. Note that the robot will not be displayed until the program is started. 

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/manual.jpg" style="width:100%;")> <\p>

### Common problems & Fixes

* Competition Controller does not appear
> 1. If the Scene Tree is not displayed, go to Tools –> Scene Tree in the top menu to display it.
> 2. Find “DEF MAINSUPERVISOR Robot” in the Scene Tree and right-click it. Click on “Show Robot Window”.

<p align="center">
<img src="https://gitlab.com/rcj-rescue-tc/erebus-document/-/raw/master/content/en/docs/Tutorials/1%20Run%20Sample/showrobot.png" width = 300)> <\p>


## Seminar Video
The seminar video can be found below. (N.B.: some of the content and visuals may vary from the latest release. Please refer to the written tutorials below the video for up to date information)
<p align="center">
<a href = "https://youtu.be/stighxiYKlo">
<img src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid1.PNG?raw=true" width = 450)>
</a>
</p>


## Introducing Your Robot
<img align = right src="https://raw.githubusercontent.com/cyberbotics/webots/master/docs/guide/images/robots/epuck/real_robot.thumbnail.jpg" width =200>
In this challenge, the robot is fixed and as Epuc (this is actually a real world robot!) Your robot has a number of components:

* **Left and Right wheels** Can be controlled independently to set the speed
* **Distance Sensors** A number of distance sensors around the robot to detect walls/objects
* **Three Cameras** Three RGB camera on the front of the robot (left, right, centre cameras) to provide visual information
* **Temperature sensors** To detect the heated victims on the left and right
* **Bottom Camera** An RGB camera on the bottom of the robot to sense the ground colour


## Field

![image](https://drive.google.com/uc?id=1HvrF1O_p7wpD4SApD3A_gSHMyiOO5bac)

The field/environment which accompanies this tutorial can be  <a id="raw-url" href="https://drive.google.com/file/d/1_SvSJFczGxnr_OfCWiB8iGYwRkC1bd2f/view?usp=sharing">downloaded here</a>. The image does not match the tutorial since the tutorial is based on release 3 rather than the most recent release. This will NOT work with the latest release. 
<p>
<p>
<p>
We also have a short video showing how to change fields <a href="https://youtu.be/VjHYlgjHD74">here</a>.

## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Investigate different speeds/motions and sensor values - what is the most efficient values for navigating around the maze?
* Alter the program to track around in the side walls of the maze.  To do this think about how you could use the distance sensors from one side of the robot to track along a wall.  You will still need to use the front distance sensors, so think carefully about what order to put you if statements for the different sensors!
* To search quicker, could you vary the speed depending on how close you are to walls/objects?  Look at using the sensor values to calculate the speed of the wheels.  

Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.com/invite/6FJxZxk).


## Exemplar Code

Below we step through the example code developed step by step, explaining what is going on. Try and build this up by yourself first, referring back to this if you need.  The full uninterrupted program can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code1.py). This code was used for the seminar video, and also runs on the latest release. 


***
If you are new to Python, please don't worry, we will try and explain as we go along.  One thing to watch out for is that the spacing/tabbing really matters, so be careful with that.  This are also many useful Python 'cheat' sheets online such as <a href="https://perso.limsi.fr/pointal/_media/python:cours:mementopython3-english.pdf"> this one </a> to help you.
***
### Step-by-Step Introduction of the Code

First we initialise the robot and sensors.  We import the controller class as we set the timestep and also the maximum velocity of the robot.  We also set create a wheel_left and wheel_right object.  (More details on the API can be found [here](https://github.com/Shadow149/RescueMaze/wiki/Abstraction-Layer)).

``` Python
from controller import Robot

timeStep = 32            # Set the time step for the simulation
max_velocity = 6.28      # Set a maximum velocity time constant

robot = Robot()

wheel_left = robot.getMotor("left wheel motor")   # Create an object to control the left wheel
wheel_right = robot.getMotor("right wheel motor") # Create an object to control the right wheel

leftSensors = []      # Create an empty list to store the left sensor values 
rightSensors = []     # Create an empty list to store the right sensor values
frontSensors = []     # Create an empty list to store the front sensor values

```
In the next step in the program, we get the distance sensor readings, stored them in the lists and enable the sensors to  update with ever time step.  

The robot has a number of distance sensors with two front, two left, two right and two backwards (for details about the robot and sensors visit the Webots site [here](https://cyberbotics.com/doc/guide/epuck) ).  The picture here shows the location of these on the robots, and how they are named (there are some additions from the original epuck robot native to the Webots environment). 
![image](https://drive.google.com/uc?id=1o9qCxWJXbhmS9oURrqRnyHzBhwGiD_lq)

Using these labels (ps0 - ps7) we can append these values to the empty list we created above, and enable them to updated with every timestep in which the simulation updates.  We do this for the two front, left and right sensors.

``` Python
frontSensors.append(robot.getDistanceSensor("ps7"))
frontSensors[0].enable(timeStep)
frontSensors.append(robot.getDistanceSensor("ps0"))
frontSensors[1].enable(timeStep)

rightSensors.append(robot.getDistanceSensor("ps1"))
rightSensors[0].enable(timeStep)
rightSensors.append(robot.getDistanceSensor("ps2"))
rightSensors[1].enable(timeStep)

leftSensors.append(robot.getDistanceSensor("ps5"))
leftSensors[0].enable(timeStep)
leftSensors.append(robot.getDistanceSensor("ps6"))
leftSensors[1].enable(timeStep)
```

Next, we create an array in which we set the speeds - we start by initialising these to the max speed (which we defined at the beginning).  We also set the 'position', we set this to be infinite, as this allows the wheels to turn infinitely, they are not limited by turning a certain amount.

``` Python
#        [left wheel speed, right wheel speed]
speeds = [max_velocity,max_velocity]

wheel_left.setPosition(float("inf"))
wheel_right.setPosition(float("inf"))

```
We set up some functions which we can then call to set the movement of the robot.  In each of these we set the speed of the left and right wheel using the speeds list.

``` Python
def turn_right():
    #set left wheel speed
    speeds[0] = 0.6 * max_velocity
    #set right wheel speed
    speeds[1] = -0.2 * max_velocity

def turn_left():
    #set left wheel speed
    speeds[0] = -0.2 * max_velocity
    #set right wheel speed
    speeds[1] = 0.6 * max_velocity

def spin():
    #set left wheel speed
    speeds[0] = 0.6 * max_velocity
    #set right wheel speed
    speeds[1] = -0.6 * max_velocity

```
Here we have the main body of the program.  First we setup a while loop that runs whilst the game is running (i.e. for the 8 minutes).  We do this using `while robot.step(timeStep) != -1:` - so while the simulation is running and progressing, this will be true, and hence the while loop will run. 

We then have a number of if statements, that check the different sensors to detect walls or obstacles.  First, we consider the left and right sensors.  There are two of each of the sensors so we loop through these using a for loop with a range of 2 ` for i in range(2):`.  Inside this, we then check to see if the sensors are below 80, and is we then turn the correct way to avoid the wall.  Now, how do we decide what sensor value to use?  The figure below shows the values that you return from the distance sensors - Y-axis is the sensor value (units), X-axis is the distance from the sensor in meters. 
<p align="center">
<img align = "center" src ="https://raw.githubusercontent.com/cyberbotics/webots/master/docs/guide/images/robots/epuck/distance_sensor_lookup_table.png" width = 400>


As you can see 80 corresponds to around xxx, which is a reasonable choice give the size of the worlds we are considering.

Next we also check the two front sensors.  Note, we put this **after** the left and right sensors as this is higher priority - we do not want to crash into walls

At the end of the while loop, the last two commands then take the speeds we have set in the speeds array, and actually set the wheels to these positions using `wheel_left.setVelocity(speeds[0])` and the equivalent for the right.

``` Python
while robot.step(timeStep) != -1:
    speeds[0] = max_velocity
    speeds[1] = max_velocity

    # Check left and right sensors to avoid walls,
    for i in range(2):                             # Loop through the two sensors for each of the left and right
        #for sensors on the left, either
        if leftSensors[i].getValue() > 0.05:
            turn_right()                           # We see a wall on the left, so turn right away from the wall
        #for sensors on the right, either
        elif rightSensors[i].getValue() > 0.05:
            turn_left()
    
    #for both front sensors
    if frontSensors[0].getValue() > 80 and frontSensors[1].getValue() > 0.05:
        spin()

    wheel_left.setVelocity(speeds[0])              # Send the speed values we have chosen to the robot
    wheel_right.setVelocity(speeds[1])
    

```