In this seminar we cover how to download and install the software, and how to generate a first robot controller to navigate around a maze like environment.

## Seminar Video
The video will be posted shortly after the tutorial session on Tuesday.

## Field 

<img align = right src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/field1.png" width =200>
The field/environment which accompanies this tutorial can be found <a id="raw-url" href="https://drive.google.com/file/d/1YZqjrugxdUkAQreEey9ReynWBo-b8qi-/view?usp=sharing">downloaded here.</a> 

We also have a short video showing how to change fields here. 

## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Move along the inner walls of the maze environment/track walls - use the distance sensors to move along a wall and follow it
* Generate maps of where you have already explored, to allow for efficient searching 

Remember, for help/advice, or if you want to share ideas, head to discord.


## Exemplar Code

Here we step through the example code developed step by step. Try and build this up by yourself first, referring back to this if you need.  The full uninterrupted program can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code1.py).


***

First we initalise the robot and sensors.  We import the controller class as we set the timeStpe and also the maximum velocity of the robot.  We also set create a wheel_left and wheel_right object.  (More details on the API can be found here).

``` Python
from controller import Robot

timeStep = 32
max_velocity = 6.28

robot = Robot()

wheel_left = robot.getMotor("left wheel motor")
wheel_right = robot.getMotor("right wheel motor")

leftSensors = []
rightSensors = []
frontSensors = []

```

For details about the robot and sensors vist the webots site here. The figure below shows the values that you return from the ultrasound sensors. 
<img src ="https://raw.githubusercontent.com/cyberbotics/webots/master/docs/reference/images/infrared.png" width = 600>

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

#        [left wheel speed, right wheel speed]
speeds = [max_velocity,max_velocity]

wheel_left.setPosition(float("inf"))
wheel_right.setPosition(float("inf"))

```
We setup some functions to control the movement of the robot.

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
Here we have the main body of the program 

``` Python
while robot.step(timeStep) != -1:
    speeds[0] = max_velocity
    speeds[1] = max_velocity

    for i in range(2):
        #for sensors on the left, either
        if leftSensors[i].getValue() > 80:
            turn_right()
        #for sensors on the right, either
        elif rightSensors[i].getValue() > 80:
            turn_left()
    
    #for both front sensors
    if frontSensors[0].getValue() > 80 and frontSensors[1].getValue() > 80:
        spin()

    wheel_left.setVelocity(speeds[0])
    wheel_right.setVelocity(speeds[1])
    

```