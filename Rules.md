Draft rules can be found [here](https://junior.robocup.org/wp-content/uploads/2020Rules/final_2020rules/RescueSim-Webot-DemosimulationRules-071920.pdf ).
These rules will be used for the upcoming online competition. Please let us know if you have any queries regarding the rules.

We summarise some of the key rules below, however, the rule should be consulted for the final definitions.

### The Maze Based Simulation Environment

<img width="300" src="https://github.com/Shadow149/RescueMaze/raw/master/docs/images/rules1.png">

Robots must search a maze like world with edge and middle 'floating walls' to find as many victims as possible.  Each game lasts 8 minutes.

### Swamps, Traps & Obstacles
<img width="300" src="https://github.com/Shadow149/RescueMaze/raw/master/docs/images/rules2.png">

* Swamp (Brown area)  - leads to speed being reduced slowing process (Should be avoided!)
* Black holes – robot drops through, and is then relocated
* Obstacles – must be navigated around

### Victims

#### Visual victims
These victims are images of “H”, “S”, or “U” which are placed on walls to be detected by the robot. 

<img  width="300" src="https://github.com/Shadow149/RescueMaze/raw/master/docs/images/rules3.png">

H: Harmed victim:   S: Stable victim  U:Unharmed victim 

#### Heated victims
Heated victims are heat sources mimicked by a red light placed on walls to be detected by the robot.

To identify a victim, the robot must stop for 3 seconds, and send the location and victim type to the game manager
The robot must be close (1/2 tile away) from the victim

* +10/+30 points per victim depending on location
* +10 points for correct identification of type!
* -5 points for misidentification 


### Lack of Progress
Robot falls through hole, or Static location for 20+ seconds. Called by team captain. (N.B.: For the online competition, this will be called by the judge running the simulation)


* -5 point deduction

###  Exit Bonus

Navigate back to the start before the end of the game for an extra 10% of your score.


### Minor deviations from the rules
* The competition will not be running on a client-server setup
* Heated victims will be detected by a temperature sensor rather than a thermal camera


