# **Introduction:**
This practical was about interfacing a Bluetooth module with Arduino and controlling a LED with an Android application. The "MIT App Inventor 2" was introduced to develop a simple application and download it on the phone. 

# **Objectives:**
The first objective was to interface the Bluetooth module with Arduino, develop a simple App to control LED in MIT Inventor 2 and control it's ON/OFF functionality.
This App controlled the ON/OFF operation of the LED. The second part, was interfacing any sensor with the WiFi module and displaying data on App and getting notifications if the value exceeds the limit.

# **Approaches/Methods:**
Our first approach was to connect the Bluetooth module with the Arduino. Then, connect the LED at the output of Arduino. The second task was to develop an Android App using MIT Inventor 2 and download the same on the Android phone to control the LED. After completing the Bluetooth interface, we proceeded with the WiFi interface to display data on the App. We developed the WiFi app for interfacing temperature sensor using MIT App Inventor.

# **Workflow:**
1. Connect the Bluetooth Module to the Arduino. Connect TX --> to Arduino's RX, RX --> Tx, VCC=5V and GND.
2. Connect LED at the output of digital pin 8.
3. Log in to the 'MIT Inventor 2' website. Create a new project, name it. Create the screen in 'Designer' tab as per the steps mentioned. 
4. In 'Blocks' tab drag and drop the coding blocks, in order to activate the screen and connect with the Arduino.
5. Download the 'MIT AI2 Companion' App on the phone from Google Play Store. Download the .apk file to the phone by Build--> App (provide QR code for .apk). In the phone's Bluetooth Settings, connect to the Bluetooth module. It will then be displayed in the MIT Inventor app after clicking on the "Bluetooth Connect" icon. Connect to it and control the ON/OFF function of LED by clicking on the ON and OFF symbol on the app. Capture the video. 
6. Then, we proceeded to the next part of sending temperature sensor data to the app using WIFI. We connected the WiFi module as done for 2nd ICP.
7. We followed the steps to develop the MIT app inventer screen for WIFI. The circuit diagram is like ICP3 for the temperature sensor and WIFI interface.

# **Circuit Diagram:**

Bluetooth Circuit Diagram

![Circuit_Diagram](https://i.ibb.co/FwYQmSm/Circuit-diagram.png)

WiFi Circuit Diagram

![WiFi_circuit](https://i.ibb.co/tqJwd4B/Wi-Fi-circuit.png)

# **Parameters :**
The Bluetooth name of the module is: DSD TECH HC-06
LED: Red 
Resistor: 220 ohm
App developed: MIT App Inventor

# **Video**
1. [Bluetooth_Connection](https://www.youtube.com/watch?v=WgC4QLwkMwE&feature=youtu.be)
2. [Android App showing Temperature from arduino](https://youtu.be/QHF4x5XkEF0)


# **Evaluation and Discussion:**
1. Initially, we had received a bad Bluetooth module, hence we were unable to connect to the module and spent most of the time on changing the code. 
2. We connected our app to the other team's module to turn Bluetooth ON/OFF
3. But, finally, we replaced the module and were successful in completing the ICP. 

# **Conclusion :**
Through this session, we learned to interface the Bluetooth module with Arduino, design Android app using MIT App Inventor and control the hardware using Bluetooth/WiFi interface. The MIT App inventor is an interesting tool to develop apps using drag and drop method.