---
layout: ../../layouts/ProjectLayout.astro
title: Quadruped Spider Robot
description: |- 
    A quadruped spider robot built in the Autonomous Vehicle Laboratory at Cal Poly Pomona for an internship under the mentorship of PhD student Karoline Braga. It can walk and avoid obstacles using an HC-SR04 ultrasonic sensor. 
    
    The robot runs on a 2S 7.4V Battery and uses an Arduino Pro Mini along with a PCA9685 Motor Driver to control 12 servos. The walking and turning gaits are accomplished through inverse kinematics. 

    More details on the build along with the individual STL files can be found in the source code linked below. 

source: https://github.com/ninayxx/quadruped_robot_project
cad: https://a360.co/4eHwVor
demo: 
---
## Development Process

I initially created 3 seperate desing proposals for my mentor to review:

1. [Quadruped Spider Robot](https://drive.google.com/file/d/1xXOo1YtEGz-a3SjAnlzZ--gikWZv5Wv0/view?usp=sharing)
2. [Human Following Robot](https://drive.google.com/file/d/1ywd-qPew9Sav3flv9r6W64WPJFT0h0Gy/view?usp=sharing)
3. [Autonomous Payload Carrier](https://drive.google.com/file/d/1FiXu5IAgSTdBAm1o7Gaa8XhJ4ouLWywe/view?usp=sharing) 

Ultimately, I decided to follow through with the Quadruped Spider Robot because it was the most impressive and feasible in the given time frame: 

>40 hours/week (June); 2 hours/week (August-December)

I first reCADed all the components provided in the original build in Autodesk Fusion360 as our servo dimensions differed slightly from the servos used in the original project. The CAD files can be found in the GitHub repository.  

| Part      | Quantity | Image |
| :-------: | :------: | :---: |
| Body Base | 1        | <img src="/assets/quadruped-spider-robot/body-base.png" alt="Body Base CAD" width="200" height="150"> |
| Body Upper | 1 | <img src="/assets/quadruped-spider-robot/body-upper.png" alt="Upper Body CAD" width="200" height="150"> | 
| Femur | 4 | <img src="/assets/quadruped-spider-robot/femur.png" alt="Femur CAD" width="200" height="150"> | 
| Left Coxa | 2 | <img src="/assets/quadruped-spider-robot/coxa-left.png" alt="Left Coxa CAD" width="200" height="150"> | 
| Right Coxa | 2 | <img src="/assets/quadruped-spider-robot/coxa-right.png" alt="Right Coxa CAD" width="200" height="150"> | 
| Left Tibia | 2 | <img src="/assets/quadruped-spider-robot/tibia-left.png" alt="Left Tibia CAD" width="200" height="150"> | 
| Right Tibia | 2 | <img src="/assets/quadruped-spider-robot/tibia-right.png" alt="Right Tibia CAD" width="200" height="150"> | 
| S Hold | 8 | <img src="/assets/quadruped-spider-robot/s-hold.png" alt="S Hold CAD" width="200" height="150"> | 

I then created a CAD assembly and CAD animation to display how the robot moves. 

## Challenges

### Incorrect Servo Dimensions:
After the first print, 

<img
    src="/assets/quadruped-spider-robot/initial-print.png"
    alt="Initial 3D Print" 
    width="300" 
/> 

I noticed that the servos did not fit into the CAD design. In fact, it was bending the 3D chassis significantly. 

