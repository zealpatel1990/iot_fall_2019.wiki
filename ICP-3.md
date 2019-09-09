# **Introduction:**
This practical session was about implementing a weather station using Arduino. We had to connect different sensors, read the data from them, and push the data to ThinkSpeak cloud using ESP8266. The basics of the different sensors and the advantages of having a customized weather station were discussed.

# **Objectives:**
The objective was to interface the following sensors with Arduino. Read data from them and display it on LCD and also push the data separately on the thinkSpeak cloud.
1. Temperature and Humidity sensor
2. Barometer
3. UV Sensor
4. Dust Sensor
5. Light Sensor
After individual implementation, integrate all the sensors and plot graphs of all the fields in ThinkSpeak server.

# **Approaches/Methods:**
Our approach was to take one sensor at a time, interface it to Arduino and display the results on the LCD and WiFi module simultaneously. But, the WiFi module was getting disconnected multiple times; hence, we displayed results on LCD first. Then, we planned to integrate all the sensors in a single code and transmit data to the ThinkSpeak cloud.  

# **Workflow:**
1. First, we connected the temperature and humidity sensor DH22 with Arduino as per the connection diagram by connecting the VCC to 5V, GND, and DATA to Pin D7 of Digital signals. We modified the code to display the results on the LCD. 
2. Then, we interfaced the Barometer by connecting the VCC to 5V, GND and SCL, SDA signals to the Arduino's SCL/SDA. Since the LCD also requires the SCL/SDA, we connected the signals through a breadboard. Modified the code for LCD and recorded the video of the results displayed on LCD.
3. Later, we joined the Light Sensor by connecting the data line to the A0 analog pin, VDD=5V, and GND. After, covering the Photo-triode with hands, the value displayed is 0.
4. Then, we interfaced Dust sensor by connecting the data line to D8 digital pin (used as pulse input), VDD=5V, and GND. It displays the concentration of dust in the air.
5. Lastly, we connected the UV sensor by connecting the data pin to the A0 analog pin. Inside the room, it will display 0 value due to unavailability of sunlight.  
6. We integrated the code for all the sensors together with the WiFi module. All the fields were pushed to the ThinkSpeak server. Following Pins were used for the inputs/outputs:
*  Temperature Sensor --> D7
* Light Sensor --> A1
* UV Sensor--> A0
* Dust Sensor --> D8
* Barometer --> SDA & SCL

# **Block Diagram:**
![Block Diagram-Weather Station](https://i.ibb.co/QbBkNX2/Block-diagram-ICP3.png)

# **Circuit:**
![](https://i.ibb.co/x3N7QYW/20190908-223147.jpg)

# **Video :**
1. [Temperature_Humidity_Sensor](https://www.youtube.com/watch?v=2LkjPAX5Q4w)

2. [Barometer_Sensor](https://www.youtube.com/watch?v=lp9vMAuT-kM)

3. [Light_Sensor](https://www.youtube.com/watch?v=XlrQIv2MNms)

4. [Dust_Sensor](https://www.youtube.com/watch?v=5fMsSSf89M8)

5. [UV_Sensor](https://www.youtube.com/watch?v=pkC2nT_yLoM)

# **Parameters :**
(Readings are shown in the lab)

Temperature: 24 degrees Celsius

Humidity: 73.9%

Pressure:98480.05 Pascal

Altitude: 239.60 meter

Light: 432 lux

Dust: concentration: 0.62 pcs/0.01 cf 

UV Sensor: Index 0 (since readings taken inside the room)

# **Evaluation and Discussion:**
1. We were facing difficulties for interfacing with the WiFi module, even after successfully connecting with the Arduino in ICP2. Hence, we completed the interface with LCD and displayed values of all sensors.
2. We changed the ESP8266 module but were still facing the issue. Later, we worked on at home and were successful in achieving WiFi connection (with same connections).
3. While implementing an integrated code, we changed the input pin to A0 for the UV sensor as it was already used for the light sensor. 

# **Conclusion :**
In ICP-3, we learned about different varieties of sensors used in the weather station. Interfacing one sensor at a time is an easy task, but interfacing all sensors at once and sending all data from the sensors to ThinkSpeak cloud service was exciting and bit difficult too.

# **Github Links :**
1. [Prerana](https://github.com/preranasam/IoT/wiki/ICP_3_Lesson_3)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)