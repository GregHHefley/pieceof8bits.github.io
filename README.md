# Team 4: Piece of 8 Bits - Line Following Robot 
Makers: Nathan Bahen, Derrick Kamara, Ryan Liang, and Meng Kang\
Objective: Build a simple "racecar" robot to detect and follow a line by reading photoresistor values.

## Components Used
1x esp32 s3 mini microcontroller\
1x L298N motor driver\
2x motors and wheels\
1x 9V battery and connector\
7x Photoresistors\
2x Breadboards\
4x Potentiometers\
Wires, 10k Ohm Resistors

## Challenge 1 - The setup
### 1A - Potentiometers
Speed and PID controls are handled by 4 potentiometers on a breadboard. Adjusting the speed changes the power being driven to the motors and their direction. PID controls stands for Proportional Integral Derivative controller.
- Proportional\
  Correction based on the error and proportional gain, which determines how aggressively the robot adjusts for error.
- Integral\
  Takes an integral over a period of time to stabilize the robot's correction.
- Derivative\
  Takes the derivative to predict the movement of the robot to correct error.

### 1B - Photoresistors
7 Photoresistors in an array process light signals. They will be tested on a white surface with a black line as a track.

### 1C - Motors
The 2 DC motors are powered by a 9V battery and managed by the L298N will bot.

### 1D - Robot Chassis
We added a mount for the ESP32 and extruded the back to give room for other components of the robot. 

## Challenge 2 - Assembling the Robot
Back view of the robot\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/back_view.jpeg" width="378" height="504">

Front view\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/front_view.jpeg" width="378" height="504">

## Challenge 3 - Following a Line
Here's the [video](https://drive.google.com/file/d/1iUlGAKrj0Ao34T_yRcJd14qXwlGVA1uB/view?usp=sharing) of the functioning robot.

### PID Controls
PID Values Chosen:

Drag Race (max speed, low P, low I)\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/drag_race.jpeg" width="378" height="504">

Frequency Sweep (mid speed, mid P, low I, high D)\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/frequency_sweep.jpeg" width="378" height="504">

Circuit (high speed, mid P, mid I, low D)\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/circuit.jpeg" width="378" height="504">

## Poster
<img width="1280" height="1920" alt="5a382483df20cdc27d144e7e51aa2732" src="https://github.com/user-attachments/assets/6c0302fd-d7fd-48c5-866a-b73d015e1b27" />

## Competition 
Scores & Ranking:\
Loop Track = 8th , 12.12 laps\
Drag Race = 9th , 15.87 s\
Frequency Sweep = 7th , 4.5 levels, 29.50 s

https://github.com/user-attachments/assets/76757c7b-8761-4073-b02d-407d3c00770c

[all race videos](https://drive.google.com/drive/folders/1tYvF0fD49bw4tg9sZu97O98dqlC_DcNd?usp=sharing)

Team Picture:\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/group.jpeg" width="378" height="504">

## Last Week Improvements
The breadboard with photoresistors on the front of the robot slid off of the duck tape, so we taped it on again. As a result, the photoresistors were aligned differently and we readjusted them and the PID controls on the seeding day before the final competition. The potentiometers were arranged in a different order than what was instructed, so we had to account for that as well. We wish we could have spotted batteries not working before spending extra time troubleshooting different issues. During testing, the robot was found to momentarily spin the wheels backwards at full speed and would also sometimes fail to turn right on the track. This was caused by the photoresistors reading too much error and being poorly aligned. A simple fix was to position the photoresistors closer to the surface and straighten them out.
