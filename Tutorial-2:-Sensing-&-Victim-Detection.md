In this seminar we cover:
* Using GPS and position sensing
* Using the camera to detect and identify victims
* Using the camera to identify swamp and trap areas

## Seminar Video
The seminar video can be found here.  This will be updated with the q&a from Wednesday evening.
<p align="center">
<a href = "https://youtu.be/8yeg3zwSqQI">
<img src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid2.PNG?raw=true" width = 450)>
</a>
</p>


## Field

<img align = right src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/field2.png" width =250>
The field/environment which accompanies this tutorial (and is shown to the right) can be  <a id="raw-url" href="https://drive.google.com/file/d/1W65XPEa7GAFh6r1nARoKkZ4zgnha56gd/view?usp=sharing">downloaded here.</a> 
This new field now includes victims in addition to having the brown 'swamp' area where speed is reduced, and also having the black 'trap hole' areas.  

We also have a short video showing how to change fields <a href="https://youtu.be/VjHYlgjHD74">here</a>. 


## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Investigate different speeds/motions and sensor values - what is the most efficient values for navigating around the maze?
* Alter the program to track around in the side walls of the maze.  To do this think about how you could use the distance sensors from one side of the robot to track along a wall.  You will still need to use the front distance sensors, so think carefully about what order to put you if statements for the different sensors!
* To search quicker, could you vary the speed depending on how close you are to walls/objects?  Look at using the sensor values to calculate the speed of the wheels.  

Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.gg/3g9bCRc).

### Upload your code!

When you have worked through your code, please do upload it here! Add a readme describing what the code does.  We want to use this to create a bank of example code, and will also select a couple of examples from each tutorial and will highlight them in the next seminar.

## Exemplar Code

Below we step through the example code developed step by step, explaining what is going on. Try and build this up by yourself first, referring back to this if you need.  The full uninterrupted program can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2.py).

***

### Stepping through the code

``` python

from controller import Robot
import math
import struct

trap_colour = b'\n\n\n\xff'
swamp_colour = b'\x12\x1b \xff'

timeStep = 32
max_velocity = 6.28

messageSent = False

startTime = 0
duration = 0

robot = Robot()

wheel_left = robot.getMotor("left wheel motor")
wheel_right = robot.getMotor("right wheel motor")

camera = robot.getCamera("camera")
camera.enable(timeStep)
camera.recognitionEnable(timeStep)

colour_camera = robot.getCamera("colour_sensor")
colour_camera.enable(timeStep)

emitter = robot.getEmitter("emitter")

gps = robot.getGPS("gps")
gps.enable(timeStep)

leftSensors = []
rightSensors = []
frontSensors = []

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

def sendMessage():
    global messageSent
    position = gps.getValues()

    if not messageSent:
        #robot type, position x cm, position z cm, victim type
        message = struct.pack('i i i c', 0, int(position[0] * 100), int(position[2] * 100), b'H')
        emitter.send(message)
        messageSent = True


def nearObject(position):
    return math.sqrt((position[0] ** 2) + (position[2] ** 2)) < 0.10

def getVisibleVictims():
    #get all objects the camera can see
    objects = camera.getRecognitionObjects()

    victims = []

    for item in objects:
        if item.get_colors() == [1,1,1]:
            victim_pos = item.get_position()
            victims.append(victim_pos)

    return victims

def stopAtVictim():
    global messageSent
    #get all the victims the camera can see
    victims = getVisibleVictims()

    foundVictim = False

    #if we are near a victim, stop and send a message to the supervisor
    for victim in victims:
        if nearObject(victim):
            stop()
            sendMessage()
            foundVictim = True

    if not foundVictim:
        messageSent = False

def avoidTiles():
    global duration, startTime
    colour = colour_camera.getImage()

    if colour == trap_colour or colour == swamp_colour:
        move_backwards()
        startTime = robot.getTime()
        duration = 2


def move_backwards():
    #set left wheel speed
    speeds[0] = -0.5 * max_velocity
    #set right wheel speed
    speeds[1] = -0.7 * max_velocity

def stop():
    #set left wheel speed
    speeds[0] = 0
    #set right wheel speed
    speeds[1] = 0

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

while robot.step(timeStep) != -1:
    if (robot.getTime() - startTime) < duration:
        pass
    else:
        startTime = 0
        duration = 0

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

        stopAtVictim()

        avoidTiles()

        wheel_left.setVelocity(speeds[0])
        wheel_right.setVelocity(speeds[1])
    
'''


