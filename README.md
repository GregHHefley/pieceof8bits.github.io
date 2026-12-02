# Team 4: Piece of 8 Bits - Line Following Robot 
Makers: Nathan Bahen, Derrick Kamara, Ryan Liang, and Meng Kang\
Objective: Build a simple "racecar" robot to detect and follow a line by reading photoresistor values.

## Components used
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
- Proportion\
  a
- Integral\
  a
- Derivative\
  a

### 1B - Photoresistors
7 Photoresistors in an array process light signals. They will be tested on a white surface with a black line as a track.

### 1C - Motors
The 2 DC motors are powered by a 9V battery and managed by the L298N will bot.

### 1D - Robot Chassis
We added a mount for the ESP32 and extruded the back to give room for other bigger components of the robot. 

## Challenge 2 - Assembling the Robot
Back view of the robot\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/back_view.jpeg" width="378" height="504">

Front view\
<img src="https://github.com/GregHHefley/pieceof8bits.github.io/blob/main/assets/front_view.jpeg" width="378" height="504">

## Challenge 3 - Following a Line
Link to video of line-following: [video](https://drive.google.com/file/d/1iUlGAKrj0Ao34T_yRcJd14qXwlGVA1uB/view?usp=sharing)

## Competition


### PID Controls
