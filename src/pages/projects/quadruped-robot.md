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

I initially created 3 seperate design proposals for my mentor to review:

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
[CAD assembly]
[Animation vid]

After the CAD files were successfully 3D printed using the Bambu Lab P1S and H2C printers in PLA, ABS, and PETG (see printing issues under the challenges tab for more details), I assembled the chassis of the robot. 
[assembly pictures]

Using the feedback from some of the members in the lab, I was able to get a general idea of how I wanted to mount the electronics. Through this project, I was introduced to soldering, and was able to pick up this cool new skill! 
[soldering images]

Here is a table of the electronics used within this project, and a wiring schematic: 
| Part      | Connections (Part Pin --> Listed Connection Pin) |
| :-------: | :------: | 
| Arduino Pro Mini | PCA9685 Motor Driver (SDA, SCL, GND)<br>HC-SR04 Sensor (Pin 2 --> Trig, Pin 3 --> Echo)<br>Breadboard (VCC --> Power Rail, GND --> Ground Rail) | 
| PCA9685 Motor Driver | Arduino Pro Mini (SDA, SCL, GND)<br>Breadboard (VCC, V+ --> Power Rail, GND --> Ground Rail)<br>Servos (Channels 0-11) | 
| LM2596 DC-DC Buck Converter | 2S 7.4V LiPo Battery (IN+ --> VCC, GND --> IN-)<br>PCA9685 (OUT+ --> V+, OUT- --> GND) | 
| 2S 7.4V LiPo Battery | LM2596 DC-DC Buck Converter (VCC --> IN+, GND --> IN-) | 


After soldering all the necessary components together, I used a breadboard to create a shared power rail between a few of the hardware components 


## Challenges
### Mesh Conversion
The original creator uploaded his sketches as STL files which when imported into AutoDesk Fusion360, appeared as meshed objects with odd geometry, making it very difficult to convert the mesh into a solid. 

<div style="display: flex; gap: 1.5rem; align-items: flex-start; justify-content: center;">
    <figure style="width: 40%; margin: 0; text-align: center;">
        <img src="/assets/quadruped-spider-robot/body-mesh.png" alt="Mesh object" style="width: 100%;" />
        <figcaption>Mesh Object</figcaption>
    </figure>
    <figure style="width: 39%; margin: 0; text-align: center;">
        <img src="/assets/quadruped-spider-robot/failed-object.png" alt="Failed solid conversion" style="width: 100%;" />
        <figcaption>Failed Solid Conversion</figcaption>
    </figure>
</div>

After lots of trial and error (repairing mesh objects, generating faces), I was able to get semi-usable solids. However, many of the converted solids still strayed from the original design, which required me to rebuild the lost faces. 

<video src="/assets/quadruped-spider-robot/mesh-conversion-struggle.mp4" autoplay muted loop playsinline style="width: 60%;"></video>

### Incorrect Servo Dimensions
After the first print, 

<img
    src="/assets/quadruped-spider-robot/initial-print.jpg"
    alt="Initial 3D Print" 
    width="300" 
/> 

I noticed that the servos did not fit into the CAD design. In fact, it was bending the 3D chassis significantly. 

### 3D Printing Issues 

### Faulty Servos 

### Incorrect Servo Blade Dimensions 

### Wiring Issues 

### Servo Mounting Errors 

### Soldering Issues 