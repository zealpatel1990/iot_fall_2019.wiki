# Introduction:
This ICP is called Tweet Bot. We basically had to connect the Arduino and Raspberry Pi through WiFi. Arduino will send the text to Raspberry Pi through WiFi and Raspberry Pi will Tweet it on Twitter. Also, after Tweet is successfully uploaded, Raspberry Pi will send Acknowledgement to the Arduino and the Arduino will blink an LED.
Here, the main task was to communicate Arduino and Raspberry Pi with each other on WiFi.

# Objectives:
1. Setup WiFi communication between Arduino and Raspberry Pi
2. Send Tweet from Arduino to Raspberry Pi using TCP.
3. Raspberry Pi must post the Tweet from Arduino on Twitter. It must also click an image through camera and post on Twitter.
4. Arduino must receive a text from Raspberry Pi after successful upload on Twitter and glow a LED.

# Approaches/Methods:
Our first approach was to send a text to Raspberry Pi from Arduino through WiFi. We chose to send the text using TCP. Then, we proceeded to read text from Raspberry Pi. Reading was complicated as Arduino UNO doesn't support the WiFiClient.h and ESP8266WiFi.h libraries. We studied the AT commands to receive. 
Simultaneously, other team members worked on Raspberry Pi Python Script to send and receive data on TCP.
Later, we did integration testing of both to successfully implement the Tweet Bot.

# Workflow:
1. We started with the Arduino sketch to connect Arduino UNO to ESP8266 on WiFi. We wrote a function to send data using TCP (TCP and UDP commands are almost the same). We used AT commands to transmit data on TCP.
2. We tested the transmission using an external TCP server. 
3. We then wrote a function to receive the text sent by Raspberry Pi. The default mode for Arduino was to listen to server responses. 
4. For indicating when to transmit the text to Raspberry Pi, we have added a tactile switch. When we press the switch, the text will be transmitted to Raspberry Pi.
5. If the switch is not pressed, the Arduino will listen if any message that is sent by Raspberry Pi. 
6. We have added a LED to indicate if the message was successfully tweeted by Raspberry Pi. String operations on the response received from Raspberry Pi was not getting executed, hence we tested the LED indication part using external TCP server.
7. On Raspberry Pi's side, we wrote a Python script to transmit and receive the text to Arduino and to post the tweet on twitter. When text received from Arduino consists of "Img", the image captured on Raspberry Pi camera is sent as a Tweet.
8. We installed the "tweepy" library for python to interact with Twitter. The consumer, access token and secret keys were provided in the script.
9. A TCP socket was created to send and receive data. Port "5005" was created for TCP. Script and detailed code is in the code repository. 

# Output:
1. Arduino and Raspberry Pi Interface

![op](https://i.ibb.co/dfF678H/output.png)
2. Tweet on Twitter

![](https://i.ibb.co/pPG8c5D/tweet-op.png)
# Parameters:
1. Arduino: TCP Client. Port used 5005.
2. Raspberry Pi: TCP Server. Port used 5005.
3. External App: Simple TCP Socket Tester

# Video:
1. [Tweet_Text](https://youtu.be/uvPhNpaqPL4)
2. [Tweet_Image](https://youtu.be/8ZsWE-ACIF0)

# Evaluation and Discussion:
Creating a TCP/UDP server on Arduino UNO was difficult at the beginning as we were not able to use the receive TCP/UDP commands. Arduino UNO does not support the Client.h library. So we implemented listening to the WiFi serial port for receiving data. We just created a TCP client. Sometimes we get garbage data on UART. Initially storing the response from the external server was challenging but we figured out the way and used WiFiread() functioned. Removed the response characters "+IPD,len," using remove() and used Trim() function to remove spaces. But these string operations were not executing when the response was sent by Raspberry Pi.  
* Output when Arduino interacts with external TCP server

![tcpser](https://i.ibb.co/GCDdpHq/response-TCP-server-app.png)

# Conclusion:
In this ICP we learned to use Arduino as TCP client and Raspberry Pi as TCP server. TCP server creation on Arduino UNO was difficult. We learned to send Tweets using Python script, TCP socket creation using Python and capturing image using Raspberry Pi to send the image to Twitter. 

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_1_Lesson_1)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)
