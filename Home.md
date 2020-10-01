Welcome to the uoa2020sg wiki!

# IMPORTANT ATTENTIONS RELATED THE STAGE GATE RULES!  
You should read this section before trying the stage gate.  
1. You have to record videos from start to finish each task. In addition, you also have to show the elapsed time in the video.
2. You have to choose suitable stage gate fields for your robot which you want to assess. Please check the following table to know which stage gate model should be used to assess your robot.  
3. You have to assess your all robots which you will use in the competition. This is meaning that you have to assess a robot again when you modified the robot, for example changing the size of robot, adding or changing arms, legs, wheels, crawlers, and other important things for effecting the real time factor of the simulator.   
4. You have to assess also any additional tools which your robot will use in the competition. This is meaning that you have to assess a tool again when you modified the tool.  

Table: The relations between robots and the stage gate fields(In the table, "V" means suitable combination). 

| Field model name | Large size robot (Ex.:DoubleArmV7) | Middle and small size robot(Ex.:AizuSpider) | Multi-copter(Ex.:Quadcopter) | 
| :-   | :-:  | :-:  | :-:  |
| SG1L |  V   |  -   |  -   |
| SG1M |  -   |  V   |  V   |
| SG2  |  V   |  V   |  -   |

## Operation Type
The operation type indicates the control system of a robot and is classified into the following three types.
### A: Autonoumous
A control system that is performed behaviors or tasks with a degree of autonomy (without external influence).
### B: Semi-autonoumous
A control system that is operated autonomously and also by a person.
### C: Remote control
A control system that is operated by a person.

## SG1L  
Choose either A or B and execute the task. 
### A: With capsule terrain
### Field Image  
![SG1L-Capsule field overview image](img/SG1L-Capsule-WholeView.png)  
Colors may vary.  
### Python Script
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1L-Capsule-DoubleArmV7A.py  

### B: Without capsule terrain
### Field Image 
![SG1L field overview image](img/SG1L-WholeView.png)  
Colors may vary.  
### Python Script 
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1L-DoubleArmV7A.py  

## SG1M  
Choose either A or B and execute the task. 
### A: With capsule terrain
### Field Image  
![SG1M field overview image](img/SG1M-Capsule-WholeView.png)  
Colors may vary.  

### Python Script1  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1M-Capsule-AizuSpiderSA.py  

### Python Script2  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1M-Capsule-Quadcopter.py  

### B: Without capsule terrain
### Field Image  
![SG1M field overview image](img/SG1M-WholeView.png)  
Colors may vary.  

### Python Script1  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1M-AizuSpiderSA.py  

### Python Script2  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG1M-Quadcopter.py  

## SG2  
### Field Image  
![SG2 field overview image](img/SG2-WholeView.png)  
Colors may vary.  

### Sample movies to show removing an obstacle pushing over a slope by each size robot.  
1. Removing the obstacle by a large size robot: [mp4(7.7MB)](img/SG2-RemovingObstacle-LargeRobot.mp4)
2. Removing the obstacle by a middle size robot: [mp4(26MB)](img/SG2-RemovingObstacle-MiddleRobot.mp4)

### Sample movies to show how to remove the angled rod correctly.  
1. Removing the angled rod by a large size robot: [mp4(5.7MB)] (img/SG2-RemovingAngledRod-LargeRobot.mp4)
2. Removing the angled rod by a middle size robot: [mp4(13MB)] (img/SG2-RemovingAngledRod-MiddleRobot.mp4)

### Python Script  
    $ ~/choreonoid/build/bin/choreonoid ~/choreonoid/ext/uoa2020sg/script/SG2-DoubleArmV7A.py  

## Submission Requirements 
Requirements <br>
A. URL for videos about SG1 and SG2. (Please use video sharing service like YouTube.) <br>
B. Information the operation type for the robot (autonomous, semi-autonomous or remote control).

You have to submit A and B to us at the following e-mail address.

## Important date
Submission deadline: October 23, 2020

## Q&A 
If you have any questions or anything, please feel free contact us. 
Contact Address: uoa-ws2020@u-aizu.ac.jp

Edited: 30th Sep. 2020
