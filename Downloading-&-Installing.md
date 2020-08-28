## Software Requirements
There are key components which make up  the simulation system.  These must each be installed.  Although installation is easy, the download and install of webots can take a little bit of time!  The three components are:

<img align="center" width="600" src="https://github.com/Shadow149/RescueMaze/raw/master/docs/images/comp.png">

1. *Webots Robot Simulator* - the simulation environment
2. *Python Version 3.7 - to write controllers for the robots
3. *Competition Controller* - Custom controller to implement the rules and scoring.

## Full installation
1. Install python 3.7 (please make sure it is version 3.7 for windows, and 3.8 if installing on macOS or linux) 64 bit from the official [website](https://www.python.org/downloads/). Check out this great [installation guide](https://realpython.com/installing-python/) if you need some help! During the install option, please make your python installation is referenced in your PATH (see picture below!)

<img align="center" width="300" src="https://github.com/Shadow149/RescueMaze/blob/master/docs/images/py.PNG?raw=true">


2. Install the Webots version (r2020a rev1) from their official [website](https://github.com/cyberbotics/webots/releases/tag/R2020a-rev1). Currently r2020a rev1 is stable with our releases. Once we have tested our platform on newer versions on Webots, this page will be updated. More information on the official Webots [Installation guide](https://cyberbotics.com/doc/guide/installation-procedure).
3. Download and extract the latest Erebus [Release Build](https://github.com/Shadow149/RescueMaze/releases). 
4. Run the world.wbt file from `\game\worlds\sampleworld.wbt`, opening it in Webots.


***

## Installing external libraries
Throughout the tutorial you will encounter the use of external libraries such as `numpy` and `opencv`. These can be installed into your python environment using a package installer tool called pip. Installation guide to get pip working on your environment can be found [here](https://pip.pypa.io/en/stable/installing/). 

Once pip is installed, external libraries can be installed easily. For example to install numpy (a numerical analysis tool) you would type `pip install numpy` in your terminal/command line. 

***
## Common problems & Fixes

* **If your Webots screen comes up blank/black. ** Copy and the download,  unzip to a separate folder before opening the world.  It should then work. 
* **Can't load a controller. **  This most likely means that Python has not been added to the Path correctly.  To adress this:
1) Check to see if Python is in your path.  Goto Command Prompt --> type PATH.  Your will get some file lcoations returned. Is Python in this?  If not add it using this method: https://datatofish.com/add-python-to-windows-path/
(Mac: type `echo $PATH`. To find the full path python3, type `which python3` in the terminal)

2) To check this has worked, open a new command prompt windows and type 'python' - python should now open

3) Now tell Webots where python is.  Open Webots --> tools--> Preferences --> python command (Mac: Webots --> Preferences).  enter 'python' of the same word used in your path. 

Mac: If python3.7 was previously installed using anaconda, it is likely to cause errors. Install a new version of python3.7 directly from the python website. This should install python in /Library/Frameworks/Python.framework/Versions/3.7/bin. In Webots —> preferences copy the full path to the newly installed python3.7 (ie.: /Library/Frameworks/Python.framework/Versions/3.7/bin/python3)

Paths are messy and frustrating, and it can take a bit of work to iron out all the issues!


* Installing packages using pip. If external libraries do not register despite having run `pip install "package name"`, see if it has indeed been installed by typing `pip list`. If not, try running `pip3 install "package name"`, and check using `pip3 list`.


***




## Word of warning:
If you delete any entities/elements within Webots or run any of the new worlds in Webots 2019b, Webots is known to either crash or not run the simulation. The same applies for Webots 2020b. Please either download Erebus if you have deleted anything by accident or reopen the world without saving changes and make sure you're running _**Webots 2020a**_.

## System Requirements
 * OS-Linux: LTS version 18.04, Linux 64 (x86-64)
 * OS-Windows: Win 10, 8.1, 7 64 bit
 * OS-Mac: macOS 10.12 'Sierra' or newer (not tested on Catalina)
 * CPU: Dual Core 2 GHz
 * RAM: 2 GB
 * Nvidia 512MB or AMD OpenGL 512MB

_Taken from Webots [System Requirements](https://cyberbotics.com/doc/guide/system-requirements)_

