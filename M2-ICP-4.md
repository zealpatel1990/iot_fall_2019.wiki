# Introduction:
This ICP was about using Robot Chassis to create a moving robot and detect obstacles. We decided to use the Raspberry Pi along with ultrasonic sensors and camera to implement the obstacle detection part.

# Objectives:
1. Use Robot Chassis along with raspberry Pi to create obstacle detecting robot.
2. Use Ultrasonic sensors to detect obstacles and change direction after detecting an obstacle.
3. Use the MIT app inventor to control the directions of the robot.
4. Click images through camera and save it local folder. Access images through the MIT app.

# Approaches/Methods:
We first proceeded ahead with the raspberry pi Python script. Then, we connected the ultrasonic sensor and the motors of the robot chassis to Raspberry Pi. Tested the motion of the chassis. We then used the .apk file for the android app to move the robot forward, backward, right and left. In the end, we implemented the image clicking part using raspberry pi.

# Workflow:
1. Write a Python script that will move the robot chassis based on inputs received from the MIT app.
2. It will take input from ultrasonic sensors to detect obstacles and change direction accordingly.
3. Connect to Raspberry Pi through SSH using putty. Install paho-mqtt by "sudo pip install paho-mqtt".
4. In the Python script, set the GPIO pins to take input from ultrasonic sensors on pin number 38 (trigger output) and 40 (Echo input).
5. Set the wheel directions pins rb= pin8; rf= pin10; lb=pin12; lf=pin16.
6. To calculate the distance, measure the start time and stop time.
7. Based on the distance, Raspberry Pi will decide if it is an obstacle and accordingly change the direction.
8. Use the Android app (after installing the .apk file) to control the directions of Robot. When the command received is "forward" from the app, the robot will forward. Similarly, it will move according to commands right, left and reverse.
9. Raspberry Pi will also take images after every 30 secs.
10. Connect the ultrasonic sensor to raspberry pi.
* Trigger--> Pin 38 of GPIO
* Echo--> Pin 40 of GPIO
* VCC--> 5V
* GND--> GND
11. Connect the Motor Drive Shield L293D with Raspberry Pi to drive the chassis motors. Connect pins as follows:
* Pin 2 --> Pin 10 GPIO
* Pin 7 --> Pin 8 GPIO
* Pin 10--> Pin 16 GPIO
* Pin 15--> Pin 16 GPIO
12. Connect Pin 3, 6 to motor1 and Pin 14, 11 of L293D to motor2.
13. Mount the raspberry pi along with breadboard on chassis.
14. Run the Python script and control the robot through the app. 

# Block Diagram
![blockdiagram](https://i.ibb.co/WvvsRw3/blockdiagram.png)

# Output:
![robo](https://i.ibb.co/269cvTt/Robot-Chassi.jpg)

# Parameters:
As per the video and workflow

# Video:
[Automatic_Moving_Robot_with_Obstacle_detection](https://www.youtube.com/watch?v=J92vnh64CWs)

# Evaluation and Discussion:
The MIT app was not able to connect through MQTT, hence we used the .apk file of an external app to control the robot.
We also faced some issues with connecting the motors with Raspberry Pi but after using the L293D, we were successfully able to move the chassis.

# Conclusion:
Through this ICP we learned to connect the chassis to raspberry pi with the motor driver and interface ultrasonic sensors with it. Controlling the robot through the app was challenging due to the limitations of the MIT app inventor. In this ICP we learned to interface hardware with Raspberry Pi.

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_5_Lesson_5)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)
