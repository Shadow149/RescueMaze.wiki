In this seminar we cover:
* Detecting heated victims & thermal imaging
* Exciting from the maze before the time limits finish.
* Ideas for extending your program further

## Submit your program for the mini-challenge!

To take part in the virtual mini-competition, [submit your code here.](https://forms.gle/RXD5wWmtV8hT5xUv6)  **The deadline for code submission is by Friday 26th, midnight, anywhere on earth.** This will be on an 'unseen' field, but it will be similar to the practise competition field given below - so test and develop using the field given below.

**The results will be released on Saturday @4pm UK Time**

## Seminar Video
The seminar video can be found below (click on the picture).  This will be updated with the q&a from Wednesday evening.
<p align="center">
<a href = "https://youtu.be/ZFzL7mkOXbI">
<img src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid3.png?raw=true" width = 450)>
</a>
</p>


## Fields

**Tutorial 3 Field**


<img align = right src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/comp2.png" width =250>
The field/environment which accompanies this tutorial (and is shown to the right) can be Field can be found <a href="https://drive.google.com/file/d/1QdL3CeOXE8mtGNxh_w3v_KyATEzpIhMy/view?usp=sharing"> here</a>.   


<p>

**Mini-Competition Practise Field**


**<a href="https://drive.google.com/file/d/1XQSQkT_eJEtorTqL7o9LaiwJgvl_7nbA/view?usp=sharing">This field</a> is an example field for the mini-competition!  Although your programs will be tested on an 'unseen' maze field, it will be similar to this.** This is an example of the full competition field.  Test and develop your program on this field!  This field is also shown on the picture on the right. 


**How to Change Fields**


We also have a short video showing how to change fields <a href="https://youtu.be/VjHYlgjHD74">here</a>. 

## Progressing your code further

After working through this tutorial, there are many way of improving your program.  We suggest some different approaches to investigate and think about.

**'Manual' Optimization**

* Optimize speed/turning/motion to explore as much of the maze as possible
* Tracking along inner floating walls (floating wall victims score higher!)
* Speed up where around empty areas to maximise area covered
* Navigate towards heated victims in the same way as non-heated
* Use the GPS values to record the location of the exit and help navigate home


**Advanced Sensing**

* Computer Vision for victim type (detecting letters).  To do this, look at using OpenCV with Python --> There are many different approaches for doing this, such as [this approach](https://www.pyimagesearch.com/2018/08/20/opencv-text-detection-east-text-detector/). 
* Use the gyroscope for more robust navigation - another sensor you can expose the gryoscope.  This can be used for identifying the direction of heading etc. Investigate how this could aim navigation

**Mapping & Search Algorithmns**

* Use the GPS to record where you have been, and encourage searching new location
* Use the GPS to generate an map – a 2D array - which contains the location of swamps/traps/walls you detect
Once you can generate maps you can look at search algorithmns, including:
* Breadth/depth first search algorithms
* A* search algorithm






Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.com/invite/6FJxZxk).

## Exemplar Code

Below we step through the example code developed step by step, explaining what is going on. Try and build this up by yourself first, referring back to this if you need.  The full uninterrupted program can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/first_controller.py).

***

### Stepping through the code
As before we import all the modules we need.
``` python
from controller import Robot
import math
import struct
```
We also now include the color of the green exit tile
``` python
trap_colour = b'\n\n\n\xff'
swamp_colour = b'\x12\x1b \xff'
exit_colour = b'\x10\xb8\x10\xff'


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

```
We are starting to work with heated victims, so we add heat sensors for the left and right, and enable these to update ever time step.
``` python

left_heat_sensor = robot.getLightSensor("left_heat_sensor")
right_heat_sensor = robot.getLightSensor("right_heat_sensor")

left_heat_sensor.enable(timeStep)
right_heat_sensor.enable(timeStep)

```
As before we now add all the distance sensors and set them to update.
``` python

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

```
We want to be able to monitor the duration the program has been running, so we record the time the program started.
``` python

program_start = robot.getTime()


```
We create a function to send messages - this takes in 4 different variables which will be `(robot_type, v1, v2, v3)` and sends the command to the controller. We can then use this function for victim ID and exciting the game
``` python
def sendMessage(robot_type, v1, v2, v3):
    message = struct.pack('i i i c', robot_type, v1, v2, v3)
    emitter.send(message)


def sendVictimMessage():
    global messageSent
    position = gps.getValues()

    if not messageSent:
        #robot type, position x cm, position z cm, victim type
        sendMessage(0, int(position[0] * 100), int(position[2] * 100), b'H')
        messageSent = True

```
We create a function to use Pythagorus to determine the distance the robot is from a position `[x,y]` which is passed to the robot.  We use this to determine how far away we are from objects or victims.
``` python

def getObjectDistance(position):
    return math.sqrt((position[0] ** 2) + (position[2] ** 2))

def nearObject(position):
    return getObjectDistance(position)  < 0.10

def getVisibleVictims():
    #get all objects the camera can see
    objects = camera.getRecognitionObjects()

    victims = []

    for item in objects:
        if item.get_colors() == [1,1,1]:
            victim_pos = item.get_position()
            victim_image_pos = item.get_position_on_image()

            victims.append([victim_pos,victim_image_pos])

    return victims

```
We add in a function to stop at heated victims and send the command to the controller.  We set the 'temperature' threshold as 32 for detecting the heated victims.  Note the attenuation is quite high, so you must be quite near the victim to detect this temperature increase.
``` python

def stopAtHeatedVictim():
    global messageSent
    
    if left_heat_sensor.getValue() > 32 or right_heat_sensor.getValue() > 32:
        stop()
        sendVictimMessage()
    else:
        messageSent = False

```
In the following function, we navigate towards a victim that we can see - for example if the victim is off to one side of the screen.  To do this - we find where the victim is in the camera frame, and find out if it is towards the right or left, and then turn the appropiate way to move towards it.
``` python

def turnToVictim(victim):
    # [x,y]
    position_on_image = victim[1]

    width = camera.getWidth()
    center = width / 2

    victim_x_position = position_on_image[0]
    dx = center - victim_x_position

    if dx < 0:
        turn_right_to_victim()
    else:
        turn_left_to_victim()

```
In some cases, we can see multiple victims. So, we need to choose which to do to, by identifying the closest and heading there first.  We do this by implementing a simple list sorting algorithmn.
``` python

def getClosestVictim(victims):
    shortestDistance = 999
    closestVictim = []

    for victim in victims:
        dist = getObjectDistance(victim[0])
        if dist < shortestDistance:
            shortestDistance = dist
            closestVictim = victim

    return closestVictim

```
Here, we choose to stop at the closets victim, using the `getClosestVictim` function to find the closest victim to approach first. 
``` python

def stopAtVictim():
    global messageSent
    #get all the victims the camera can see
    victims = getVisibleVictims()

    foundVictim = False

    if len(victims) != 0:
        closest_victim = getClosestVictim(victims)
        turnToVictim(closest_victim)

    #if we are near a victim, stop and send a message to the supervisor
    for victim in victims:
        if nearObject(victim[0]):
            stop()
            sendVictimMessage()
            foundVictim = True

    if not foundVictim:
        messageSent = False

```
Next we have a function to avoid the tiles + swamp
``` python

def avoidTiles():
    global duration, startTime
    colour = colour_camera.getImage()

    if colour == trap_colour or colour == swamp_colour:
        move_backwards()
        startTime = robot.getTime()
        duration = 2

```
We create a number of functions which set various directions of movement to allow us to respond to seeing a victim etc.
``` python

def turn_right_to_victim():
    #set left wheel speed
    speeds[0] = 1 * max_velocity
    #set right wheel speed
    speeds[1] = 0.8 * max_velocity

def turn_left_to_victim():
    #set left wheel speed
    speeds[0] = 0.8 * max_velocity
    #set right wheel speed
    speeds[1] = 1 * max_velocity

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

```
We now start the while, which runs the logical flow of the program
``` python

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

```
In this while loop, we add in the functions to stop at the victim and the heated victim
``` python

        stopAtVictim()
        stopAtHeatedVictim()

        avoidTiles()

```
This if loop is used to exit the maze.  First, we find out how long the controller has been running using `robot.getTime() - program_start` if this is greater than 6 minutes `6*60` we then start looking for the exit color. If the camera sees this color, we are then on the exit tile, so we can send the message to the controller using ` sendMessage(0,0,0,b'E')` where we set the last caracter of the message of `E`. 
``` python

        if (robot.getTime() - program_start) > (6*60):
            if colour_camera.getImage() == exit_colour:
                sendMessage(0,0,0,b'E')

        wheel_left.setVelocity(speeds[0])
        wheel_right.setVelocity(speeds[1])
```
