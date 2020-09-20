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

### Changes from the seminar video for this tutorial

Some of the content and visuals may vary from the latest release, since the June seminars were based on [Release 3](https://github.com/Shadow149/RescueMaze/releases/tag/v1.1.1). 

Some of the major changes you may encounter are as such: 
* Different robot size
* Different method of detecting visual victims
* Change in method of sending data to the game controller


## Field

<img align = right src="https://drive.google.com/uc?id=11VVWFvt7ZVSvMofYUDhqdLZgr6_uPsyy" width =250>
The field/environment which accompanies the seminar video can be  <a id="raw-url" href="https://drive.google.com/file/d/1W65XPEa7GAFh6r1nARoKkZ4zgnha56gd/view?usp=sharing">downloaded here.</a> 
This field now includes victims in addition to having the brown 'swamp' area where speed is reduced, and also having the black 'trap hole' areas - compared to the first seminar video found in [tutorial 1](https://github.com/Shadow149/RescueMaze/wiki/Tutorial-1:-Introduction-to-the-platform-and-first-steps). This world will NOT work with the latest release (only with release 3), but it is here for reference if anyone would like to have a go at it.

We also have a short video showing how to change fields <a href="https://youtu.be/VjHYlgjHD74">here</a>. 


## Tasks/Activities
After working on this seminar, work through the following tasks (of increasing difficulty):
* Can you detect all of the the visual victims
* 'Map' the field as you go, generate a 2D array and as you move around, store in this what is at that particular location -  e.g. swamp/trap, so you can then avoid in the future
* Monitoring the timer, to ensure that you can exit before the end of the 8 minutes
* Add on detection for the different victim types using vision

Remember, for help/advice, or if you want to share ideas, head to [discord](https://discord.com/invite/6FJxZxk).


## Exemplar Code

The full uninterrupted program used in the seminar can be found [here](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2.py). This code will only run with release 3.

Below we dive into the [example code](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2_webinar_updated.py) developed step by step, explaining what is going on. This is an up to date version of code discussed in the seminar video, able to run including and after release 6. 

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

Some variables are predefined to be later used in the code. Here they are all threshold distances from the robot for a particular event to be triggered. 
``` python
# Threshold for detecting the wall 
sensor_value = 0.05

# Threshold for the victim being close to the wall
victimProximity = 0.03
```

We also now setup some variables which are going to help us monitor how long we have running, and also to help send a message to the controller, we will come back to these later.


``` python
# Default setting for the "messageSent" variable
messageSent = False

# Variables related to timers and delays
startTime = 0
duration = 0
victimDetectedGlobal = False
victimTimer = 0

```
Again, we initialise the robot, and 'get' objects for the wheels

``` python

robot = Robot()

wheel_left = robot.getMotor("left wheel motor")
wheel_right = robot.getMotor("right wheel motor")

```
Now, we can also get more sensors.  First, we start with the cameras.  If you remember, there are three cameras on the front of the robot - the details of the sensor locations are below:

<img src="https://drive.google.com/uc?id=1o9qCxWJXbhmS9oURrqRnyHzBhwGiD_lq" width = 400>

As we did with the wheels, we 'get the camera' object, and enable the camera with `camera.enable(timeStep)` which sets the camera feed to update with ever time step. We also enable recognition. Although here all three cameras are enabled, only one will be used for this example code. 

``` python

# Get the centre camera
camera = robot.getCamera("camera_centre")
camera.enable(timeStep)
camerar = robot.getCamera("camera_right")
camerar.enable(timeStep)
cameral = robot.getCamera("camera_left")
cameral.enable(timeStep)

```
We now do the same procedure or 'adding' the different sensors and enabling them.  We do this firstly for the color_sensor, and then the emitter (used for communicating between the robot and the game controller) and finally the GPS.  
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
Now we have established sensors.  We start setting up some functions which we will later call. The first one is used to detect visual victims by identifying the white outline of each victim using computer vision. Once it retrieves the image of the particular camera is being used (notice `camera` is in the argument of the function), it first converts it into greyscale using `cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)`. Then it applies a threshold to see which parts are inherently bright (i.e.: the white areas) using `cv2.threshold(gray, 140, 255, cv2.THRESH_BINARY)[1]`. Whatever remains after the thresholding process it obtains the contours of the thresholded image. Finally, the area of the thresholded sections of the image is checked. If the area is too small, then it will disregard the measurement to avoid any misdetections.

An extension would be to use OpenCV to write functions that will distinguish between the three visual victim types, 'H', 'S', and 'U'. 

``` python
# Function to detect visual victims
def detectVisualSimple(image_data, camera):

    if usecamera:
        coords_list = []
        img = np.array(np.frombuffer(image_data, np.uint8).reshape((camera.getHeight(), camera.getWidth(), 4)))
        img[:,:,2] = np.zeros([img.shape[0], img.shape[1]])


        #convert from BGR to HSV color space
        gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
        #apply threshold
        thresh = cv2.threshold(gray, 140, 255, cv2.THRESH_BINARY)[1]

        # draw all contours in green and accepted ones in red
        contours, h = cv2.findContours(thresh, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE)
        
        for c in contours:
            if cv2.contourArea(c) > 1000:
                coords = list(c[0][0])
                coords_list.append(coords)
                print("Victim at x="+str(coords[0])+" y="+str(coords[1]))

        return coords_list

    else: 
        return 0
``` 


The two functions below are to send messages between the robot and the controller.  We need this for the robot to score points! the robot must send a message to the controller with the victim type and location to the controller to indicate that a 'victim' has been found.

In `sendVictimMessage ` - we get the position using the gps `gps.getValues()`.  We also ensure messageSent (which we established close to the beginning) is a global variable.  We make sure that messageSent is not true (i.e. not already sending a message), and then we send a message.  Messages must be sent using a certain order: [position x cm, position z cm, victim type]. We parse this data to the function `sendMessage ` to be sent to the game controller. 

In `sendMessage ` we package this in a 'struct'.  Inside this `struct.pack()` we first identify the format of the variables we are sending `'i i c'`  this corresponds to sending an [integer integer character].  This is then followed with the actual values: `int(position[0] * 100), int(position[2] * 100), victimType`. victimType is set by what victim is detected later in the code. 'H' for harmed visual victim, 'S' for stable visual victim, 'U' for unharmed visual victim, and 'T' for heated (temperature) victim. 
 

``` python
# Sends a message to the game controller
def sendMessage(v1, v2, victimType):
    message = struct.pack('i i c', v1, v2, victimType)
    emitter.send(message)


# Sents a message of the game controller that a victim (of a certain type) has been detected
def sendVictimMessage(victimType='N'):
    global messageSent
    position = gps.getValues()

    if not messageSent:
        #robot type, position x cm, position z cm, victim type
        # The victim type is hardcoded as "H", but this should be changed to different victims for your program
        # Harmed = "H"
        # Stable = "S"  
        # Unharmed = "U"
        # Heated (Temperature) = "T"
        sendMessage(int(position[0] * 100), int(position[2] * 100), victimType)
        messageSent = True

``` 

The next function is used to determine when the robot is near the victim. Recall the variable defined in the beginning of the code `victimProximity `, which will be the threshold value. 

The function then returns true if it is less than the value set by `victimProximity `.

``` python
# return True/False if the robot is near an object. Change the 
def nearObject(position):
    return position < victimProximity
``` 


The next function finds all the victims that the camera can see, using the function `detectVisualSimple ` defined previously.  We acquire coordinate information of where the victim is on the camera view. We also acquire the distance from the robot to the wall. This is the approximate measure of how far away the victim would be from the robot. Finally, in the for loop, `for coord in coords:`, the distance information is added (appended) to the coordinate information. If no victims were detected there would not be any coordinate information, therefore this function will return `None`. 


``` python
# Get visible victims using the raw camera input and a simple opencv function
def getVisibleVictims():
    victims= []
    img = camera.getImage()
    coords = detectVisualSimple(img, camera)

    distance_to_wall = frontSensors[1].getValue()

    for coord in coords:
        victims.append([distance_to_wall,coord])

    return victims
``` 

We next have a function which firstly finds visible victims.  Following this, when we are nearObject is true for that victim, we send the message to the controller. The boolean variable `victimDetectedGlobal` is set to true here in order to transition into a different loop which will be explained later in this tutorial. 

``` python
# Stop at a victim once it is detected
def stopAtVisualVictim():
    global messageSent, victimDetectedGlobal
    #get all the victims the camera can see
    victims = getVisibleVictims()

    foundVictim = False

    #if we are near a victim, stop and send a message to the supervisor
    for victim in victims:
        if nearObject(victim[0]) and not foundVictim and not victimDetectedGlobal:
            stop()
            sendVictimMessage('H') # <- Put detected victim type here
            print("Found visual victim!!")
            foundVictim = True

            victimDetectedGlobal = True

    if not foundVictim:
        messageSent = False

``` 
The next function uses the camera - if we see either the trap or swamp color, we move backwards to avoid them. Note the use of `startTime = robot.getTime()` and `duration = 2`. The first command is used to "reset" a timer and the second command is used to set how long (in seconds) you would like to maintain a particular movement, in this case defined by `move_backwards()`. 

``` python

# Avoid holes and swamps by looking at the RBG colour of the camera
def avoidTiles():
    global duration, startTime
    colour = colour_camera.getImage()

    if colour == hole_colour or colour == swamp_colour:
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
We next move onto the while loop which controls the main program flow. There are some changes from tutorial 1. Inside the while loop have an if statement. The first section is responsible to "hold" any movement commands during the duration you specified (e.g.: in the `avoidTiles()` function). Essentially, during the duration nothing else will happen to the robot. 

``` python
if (robot.getTime() - startTime) < duration:
        pass
``` 

Below this, we have an else-if statement. This section effectively acts like a second timer for victim detection. Once a victim is detected, the variable `victimDetectedGlobal` is set to true, and the timer `victimTimer` is reset. If these two conditions are met, the main loop will be inside this else-if statement, until 3 seconds has passed which is the amount of time the robot needs to stop by a victim to gain points. Once the 3 seconds are over, the robot spins for 0.5 seconds to move away from the victim. This is a way for the robot to not detect the same victim twice in a row, but it is advised for better ways to be explored. 

``` python
elif victimDetectedGlobal:

    if (robot.getTime() - victimTimer) > 3: 
        print("Move away from victim")
        spin()
        wheel_left.setVelocity(speeds[0])
        wheel_right.setVelocity(speeds[1])

        startTime = robot.getTime()
        duration = 0.5
        victimDetectedGlobal = False
``` 

Finally we return to the most state the robot is in most of the time, used to explore and move around in the field. While most sections are similar, there are some additions from tutorial 1. These are the functions called to detect victims and the hole/swamps. 

``` python
else:
    startTime = 0
    duration = 0

    speeds[0] = max_velocity
    speeds[1] = max_velocity

    for i in range(2):
        #for sensors on the left, either
        if leftSensors[i].getValue() < sensor_value:
            turn_right()
        #for sensors on the right, either
        elif rightSensors[i].getValue() < sensor_value:
            turn_left()
    
    # See if the front distance sensors are seeing anything ahead of itself
    if frontSensors[0].getValue() < sensor_value and frontSensors[1].getValue() < sensor_value:
        spin()

    # Detect victims
    if usecamera:
        stopAtVisualVictim() 

    if victimDetectedGlobal:
        stop()
        victimTimer = robot.getTime()


    # Avoid if any tiles are detected
    avoidTiles()

    # Set the velocities of the wheels
    wheel_left.setVelocity(speeds[0])
    wheel_right.setVelocity(speeds[1])
``` 

## Using the in-built visual victim detection API

If you wish to use the in-built visual victim detection API instead of using OpenCV, follow these instructions using the [alternative sample code](https://github.com/Shadow149/RescueMaze/blob/master/docs/tutorials/code2_using_inbuilt_API.py). There are three main changes. 

Firstly, `detectVisualSimple` is deleted since we are not using OpenCV any more. 

Secondly, when calling the camera, add an extra line after enabling the camera as such: 
``` python
camera = robot.getCamera("camera_centre")
camera.enable(timeStep)
camera.recognitionEnable(timeStep)
``` 
(similar thing for left and right camera)

Thirdly, three functions are modified to fit this API: `nearObject`, `getVisibleVictims`, and `stopAtVisualVictim`.  

``` python
# return True/False if the robot is near an object.
def nearObject(position):
    return math.sqrt((position[0] ** 2) + (position[2] ** 2)) < victimProximity


# Get visible victims using the raw camera input and a simple opencv function
def getVisibleVictims():
    #get all objects each camera can see

    victims = []
    cameras = [camera, cameral, camerar]

    for cam in cameras:
        objects = cam.getRecognitionObjects()

        for item in objects:
            if item.get_colors() == [1,1,1]:
                victim_pos = item.get_position()
                victims.append(victim_pos)

    return victims


# Stop at a victim once it is detected
def stopAtVisualVictim():
    global messageSent, victimDetectedGlobal
    #get all the victims the camera can see
    victims = getVisibleVictims()

    foundVictim = False

    #if we are near a victim, stop and send a message to the supervisor
    for victim in victims:
        if nearObject(victim) and not foundVictim and not victimDetectedGlobal:
            stop()
            sendVictimMessage('H') # <- Put detected victim type here
            print("Found visual victim!!")
            foundVictim = True

            victimDetectedGlobal = True

    if not foundVictim:
        messageSent = False
``` 

The `nearObject` now uses the Pythagoras theorem to find the distance from the robot to the victim. This is because the in built API will return the correct relative position from the robot. The function `getVisibleVictims` goes through all the cameras and visible objects to then append them into a list `victims` which is returned. Finally, `stopAtVisualVictim` is slightly changed by calling `nearObject(victim)` (instead of `nearObject(victim[0])` in the original sample code). 