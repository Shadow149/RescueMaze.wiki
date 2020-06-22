In this seminar we cover how to download and install the software, and how to generate a first robot controller to navigate around a maze like environment.

## Seminar Video
The seminar video can be found below.  This will be updated with the q&a from Tuesday evening.

<a href = "https://youtu.be/stighxiYKlo">
<img src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid1.PNG?raw=true" width = 300)>
</a>

[![Watch the video](https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid1.PNG?raw=true width = 300)](https://youtu.be/stighxiYKlo)


## Introducing Your Robot
<img align = right src="https://raw.githubusercontent.com/cyberbotics/webots/master/docs/guide/images/robots/epuck/real_robot.thumbnail.jpg" width =200>
In this challenge, the robot is fixed and as Epuc (this is actually a real world robot!) Your robot has a number of components:

* **Left and Right wheels.** Can be controlled independently to set the speed
* **Distance Sensors.** A number of distance sensors around the robot to detect walls/objects
* **Camera**. An RGB camera on the front of the robot to provide visual information 

## Field

<img align = right src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/field1.png" width =200>
The field/environment which accompanies this tutorial (and is shown to the right) can be  <a id="raw-url" href="https://drive.google.com/file/d/1YZqjrugxdUkAQreEey9ReynWBo-b8qi-/view?usp=sharing">downloaded here.</a> 
<p>
<p>
<p>
We also have a short video showing how to change fields here. 


## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Move along the inner walls of the maze environment/track walls - use the distance sensors to move along a wall and follow it
* Generate maps of where you have already explored, to allow for efficient searching 

Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.gg/3g9bCRc).


## Exemplar Code

Belwo we step through the example code developed step by step, explaining what is going on. Try and build this up by yourself first, referring back to this if you need.  The full uninterrupted program can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code1.py).


***
If you are new to Python, please don't worry, we will try and explain as we go along.  One thing to watch out for is that the spacing/tabbing really matters, so be careful with that.  This are also many useful Python 'cheat' sheets onlinie such as <a href="https://perso.limsi.fr/pointal/_media/python:cours:mementopython3-english.pdf"> this one </a> to help you.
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

The robot has an number of distance sensors with two front, two left, two right and two backwards (for details about the robot and sensors vist the webots site [here](https://cyberbotics.com/doc/guide/epuck).  The picture here shows the location of these on the robots, and how they are named:
<p align="center">
<img align = center src="https://raw.githubusercontent.com/cyberbotics/webots/master/docs/guide/images/robots/epuck/sensors_and_leds.png" width = 400>
</p>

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

Next, we create an array in which we set the speeds - we start by initalizing these to the max speed (which we defined at the beginning).  We also set the 'position', we set this to be infinite, as this allows the wheels to turn infinitely, they are not limited by turning a certain amount.

``` Python
#        [left wheel speed, right wheel speed]
speeds = [max_velocity,max_velocity]

wheel_left.setPosition(float("inf"))
wheel_right.setPosition(float("inf"))

```
We setup some functions which we can then call to set the movement of the robot.  In each of these we set the speed of the left and right wheel using the speeds list.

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
<zp

<\p>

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
        if leftSensors[i].getValue() > 80:
            turn_right()                           # We see a wall on the left, so turn right away from the wall
        #for sensors on the right, either
        elif rightSensors[i].getValue() > 80:
            turn_left()
    
    #for both front sensors
    if frontSensors[0].getValue() > 80 and frontSensors[1].getValue() > 80:
        spin()

    wheel_left.setVelocity(speeds[0])              # Send the speed values we have choosen to the robot
    wheel_right.setVelocity(speeds[1])
    

```