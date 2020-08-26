## Content Summary

In this Tutorial we are covering: 
* Using GPS and position sensing
* Using the camera to detect visual victims
* Using the colour camera to identify swamp and trap areas

## Seminar Video
The seminar video can be found below (click on the picture). 
<p align="center">
<a href = "https://youtu.be/8yeg3zwSqQI">
<img src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/vid2.PNG?raw=true" width = 450)>
</a>
</p>

### Changes from the seminar video

Some of the content and visuals may vary from the latest release, since the June seminars were based on [Release 3](https://github.com/Shadow149/RescueMaze/releases/tag/v1.1.1). 

Some of the major changes you may encounter are as such: 
* Different robot size
* Different method of detecting visual victims
* Change in method of sending data to the game controller


## Field

<img align = right src="https://drive.google.com/uc?id=11VVWFvt7ZVSvMofYUDhqdLZgr6_uPsyy" width =250>
The field/environment which accompanies the seminar video can be  <a id="raw-url" href="https://drive.google.com/file/d/1W65XPEa7GAFh6r1nARoKkZ4zgnha56gd/view?usp=sharing">downloaded here.</a> 
This field now includes victims in addition to having the brown 'swamp' area where speed is reduced, and also having the black 'trap hole' areas - compared to the first seminar video found in [tutorial 1](https://github.com/Shadow149/RescueMaze/wiki/Tutorial-1:-Introduction-to-the-platform-and-first-steps).   

We also have a short video showing how to change fields <a href="https://youtu.be/VjHYlgjHD74">here</a>. 


## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Can you detect all of the the visual victims
* 'Map' the field as you go, generate a 2D array and as you move around, store in this what is at that particular location -  e.g. swamp/trap, so you can then avoid in the future
* Monitoring the timer, to ensure that you can exit before the end of the 8 minutes
* Add on detection for the different victim types using vision

Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.com/invite/6FJxZxk).


## Exemplar Code

The full uninterrupted program used in the seminar can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2.py).

Below we dive into the [example code](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2_webinar_updated.py) developed step by step, explaining what is going on. This is an up to date version of code discussed in the seminar video.

Try and build this up by yourself first, referring back to this if you need.  

***

### Stepping through the code

First, as in the day 1 tutorial, we start by importing the Robot class. We also import math and struct as these are going to be used in the code.

``` python

from controller import Robot
import math
import struct

```
This seems like a lot but it is not much. Here we try to import opencv (cv2) and numpy using the `try`/`except` commands. These are external packages which needs to be installed into your python environment. The code will still work without these installed, but it won't do visual victim detection. 

For opencv type refer to [here](https://pypi.org/project/opencv-python/), and for numpy refer to [here](https://pypi.org/project/numpy/).

Please refer to the [download and installation guide](https://github.com/Shadow149/RescueMaze/wiki/Downloading-&-Installing) for the procedure. 

``` python
usecamera = False
try:
    import cv2
    import numpy as np
    usecamera = True
    print("Camera-based visual victim detection is enabled.")
except:
    print("[WARNING] Since OpenCV and numpy is not installed, the visual victim detection is turned off. \
        Run 'pip install opencv-python' to install OpenCV and 'pip install numpy' on your terminal/command line.\
        If you have python2, try 'pip3 install' rather than 'pip install'. ")
```


In this world we are now dealing with black trap holes and brown swamps.  To aid detection later we are going to define the colour of these.  We do this by converting the color in the binary value, using the  `b'color'` format. Here we are assuming that the hole and swamp colour is a particular RGB value. You may want to make sure that this is the case so the robot does in fact detect them. To do so, run the [calibration code](https://github.com/Shadow149/RescueMaze/blob/master/player_controllers/calibrateColourSensor.py) in order to print out on the console what values the colour camera is sensing once the robot is above these tiles. 



``` python

hole_colour = b'\x1e\x1e\x1e\xff'
swamp_colour = b'R\x89\xa7\xff'

```
As previously we need to set the timeStep (must be a multiple of 16), and also the upper bound on velocity.

``` python
timeStep = 32
max_velocity = 6.28

```
``` python
# Threshold for detecting the wall 
sensor_value = 0.05

# Threshold for the victim being close to the wall
victimProximity = 0.03
```
We also now setup some variables which are going to help us monitor how long we have running, and also to help send a message to the controller, we will come back to these later.


``` python
messageSent = False

startTime = 0
duration = 0

```
Again, we initalize the robot, and 'add' objects for the wheels

``` python

robot = Robot()

wheel_left = robot.getMotor("left wheel motor")
wheel_right = robot.getMotor("right wheel motor")

```
Now, we can also get more sensors.  First, we start with the cameras.  If you remember, there are three cameras on the front of the robot - the details of the sensor locations are below:

<img src="https://drive.google.com/uc?id=1o9qCxWJXbhmS9oURrqRnyHzBhwGiD_lq" width = 400>

As we did with the wheels, we 'get the camera' object, and enable the camera with `camera.enable(timeStep)` which sets the camera feed to update with ever time step. We also enable recognition.  

``` python

# Get the centre camera
camera = robot.getCamera("camera_centre")
camera.enable(timeStep)
camera.recognitionEnable(timeStep)

```
We now do the same procedure or 'adding' the different sensors and enabling them.  We do this firstly for the color_sensor, and then the emitter and finally the GPS.  
``` python
colour_camera = robot.getCamera("colour_sensor")
colour_camera.enable(timeStep)

emitter = robot.getEmitter("emitter")

gps = robot.getGPS("gps")
gps.enable(timeStep)

``` 
Now, as in tutorial 1, we add all the distance sensors, and add these to arrays which include the sensors readings.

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
Now we have established sensors.  We start setting up some functions which we will later call.  The first is to send messages between the robot and the controller.  We need this for the robot to score points! the robot must send a message to the controller with the victim type and location to the controller to indicate that a 'victim' has been found.

In this function - we get the position using the gps `gps.getValues()`.  We also ensure messageSent (which we established close to the beginning) is a global variable.  We make sure that messageSent is not true (i.e. not already sending a message), and then we send a message.  Messages must be sent using a certain order: [position x cm, position z cm, victim type].  We package this in a 'struct'.  Inside this `struct.pack()` we first identify the format of the variables we are sending `'i i c'`  this corresponds to sending an [integer integer character].  This is then followed with the actual values: `int(position[0] * 100), int(position[2] * 100), b'H'`.
 

``` python
def sendMessage():
    global messageSent              # Establish messageSent as a global variable
    position = gps.getValues()

    if not messageSent:
        #robot type, position x cm, position z cm, victim type
        message = struct.pack('i i c', int(position[0] * 100), int(position[2] * 100), b'H')
        emitter.send(message)
        messageSent = True
``` 
The next function is used to find when the robot is <0.1 m from the victim.  We do this using Pythagoras theorem to find the distance:
<img src="https://i0.wp.com/pythagoras.nu/wp-content/uploads/2019/03/pythagoras-theorem.png?fit=480%2C352&ssl=1" width = 200>

The function then returns true if it is within 0.1m.

``` python
def nearObject(position):
    return math.sqrt((position[0] ** 2) + (position[2] ** 2)) < 0.10

``` 

<!--- NOT EDITED BELOW --->
The next function finds all the victims that the camera can see, we do this using the camera.  We look for items which are white, colour `[1,1,1]`.  We then append these to a list of victim positions.  We can then use these positions to move to within 0.1m from the victims.

``` python
def getVisibleVictims():
    #get all objects the camera can see
    objects = camera.getRecognitionObjects()

    victims = []

    for item in objects:
        if item.get_colors() == [1,1,1]:
            victim_pos = item.get_position()
            victims.append(victim_pos)

    return victims
``` 
We next have a function which firstly finds visible victims.  Following this, when we are nearObject is true for that victim, we send the message to the controller.

``` python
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

``` 
The next function uses the camera - if we see either the trap or swamp color, we move backwards to avoid them.

``` python

def avoidTiles():
    global duration, startTime
    colour = colour_camera.getImage()

    if colour == trap_colour or colour == swamp_colour:
        move_backwards()
        startTime = robot.getTime()
        duration = 2
``` 
Now, we have the same movement functions we had in Tutorial 1.

``` python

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
We next move onto the while loop which controls the main program flow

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
now, we add in functions to check to stop at victims, and also to avoid the tiles

``` python

        stopAtVictim()

        avoidTiles()

        wheel_left.setVelocity(speeds[0])
        wheel_right.setVelocity(speeds[1])
  
'''


