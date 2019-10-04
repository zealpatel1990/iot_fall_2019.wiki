# **Introduction**
This lab introduced us to the custom node creation in Node-Red. Creating a Node in Node-Red requires knowledge of JavaScript, HTML and creating package using .json. The JavaScript file describes what functionality the node has, HTML file describes how the node looks and it's properties while the .json file packages it together as a single node i.e. an npm module. This lab also discusses the use of Arduino Node in Node-Red and it's configuration.

# **Objectives:**
There were 4 objectives for the ICP.
1. Creating a lower-case node in Node-red
2. Creating a Celsius to Fahrenheit converter node in Node-Red
3. Installing Arduino node in Node-red and toggling a LED connected to Arduino.
4. Traffic Light Controller using Node-Red and Arduino.

# **Approaches/Methods:**
Our approach was to execute each objective step by step. We first learned to create custom nodes in Node-Red for upper-case to lower-case and Celsius to Fahrenheit conversion. Secondly, we moved towards interfacing Arduino with Node-Red and implemented the traffic light controller.

# **Workflow:**
## Creating Node
1. Create 3 files in a folder for JavaScript, HTML, and package.json. 
2. Write a module in JavaScript for converting into lower-case and HTML code for the node.
3. Start command prompt window in the folder where these 3 files are placed.
4. Type " npm init" command and it will walk through the process for creating package.json file.
5. After creating the file with the name "node-red-contrib-<filename>-lower-case", edit it and write a code for Node-Red. Fere the source code in ICP7 folder for this file.
6. Save the file. In the same command prompt window type "npm link"
7. Open another command prompt window and enter the .node-red directory. Type "npm link node-red-contrib-<filename>-lower-case". This will link the package with the local node-red modules.
8. Type "npm node-red" to start the node-red. Type the "http://localhost:1880/" to start creating the flow.
9. Use inject node, lower-case node (newly added to functions) and debug node.
10. Configure the inject to string mode and type an uppercase word. Deploy the flow and check output in the debug window. It will show the lower-case converted word.
11. Follow the same procedure for the celsius to Fahrenheit conversion node. Filename "node-red-contrib-icp7-c2f"
12. For creating the flow use the openweathermap node and provide the API keys. Connect it to the C_to_F node and then to the debug node. A function node can be added to append "degree F" to the converted temperature. Deploy and activate the timestamp and check output in the debug window.

## Interfacing Arduino with Node-Red
1. First, we have to install the Arduino node in Node-Red. Go in command prompt and in .node-red folder. Type following commands. These will install Arduino node. Start Node-Red and connect to localhost.
    cd .node-red
    npm install node-red-node-arduino
2. In Arduino IDE, we have to use Standard Firmata. Open IDE, go in File--> Examples--> Firmata--> Standard Firmata.
3. Open it and upload the sketch into Arduino.
4. IDE and Node-Red use the same serial port hence, they will not work simultaneously.
5. In the Node-Red window, pull inject node, function node, and output node of Arduino. 
6. Configure the output node to set the serial port, Pin type as digital and pin number where LED is connected.
7. Write a JavaScript code in function node to toggle the LED.
8. Connect a LED at the pin 13 or use the led on the Arduino board to verify the flow.
9. Second part is to implement a traffic light controller with Node-Red.
10. Pull an inject node, function node and 3 Arduino output nodes. 
11. In function node, set the number of outputs to 3.
12. Write a code to implement the sequential flashing of Red, Green, and Yellow. 
13. We can use the same Firmata from the previous task and directly connect Arduino with Node-Red.
14. Verify the output on hardware.

 
# **Flow Diagram:**
1. Creating Lower-case node in Node-Red
![Lowercase](https://i.ibb.co/JFxb1HD/lowercase.png)
2. Creating Celsius to Fahrenheit conversion node in Node-Red
![C2F](https://i.ibb.co/NFNB05X/C2F.png)
3. Connecting Arduino with Node-Red for blinking of LED
![LED-blink](https://i.ibb.co/yB8RZHf/LED-blink.png)
4. Traffic Light Controller using Node-Red with Arduino
![TLC](https://i.ibb.co/WGP01X3/traffic-light-controller.png)

# **Parameters:**
The parameters are as per the flow diagram and video.

![Code_LED_Toggle](https://i.ibb.co/vjvB5Pt/led-toggle-code.png)

![TLC1](https://i.ibb.co/pLKDXRP/Traffic-controller-code.png)

# **Video:**
1. [Creating-Lower-case-node](https://youtu.be/_fooCJ8EZIE)
2. [Creating-temperature-conversion-node](https://youtu.be/FXREszPoc30)
3. Connecting Arduino with Node-red

   [LED_Toggle_Arduino_with_Node-red](https://www.youtube.com/watch?v=mXyMoVgfBkE)
 
   [LED_blinking_Node-Red](https://www.youtube.com/watch?v=cYQDY1XZgtU)
4. [Traffic_Light_Controller_using_Node_Red](https://www.youtube.com/watch?v=xnFhRbX-myo)
   
# **Evaluation and Discussion:**
Creating modules in JavaScript, writing an HTML code, and compiling it was a little difficult at the beginning. For one of our teammates, the "Install" command was not working to create a custom node. So, she used the "Link" command. "Install" command worked for us. Also, the Arduino sometimes takes time to connect through the serial port to Arduino.

# **Conclusion:**
Through this ICP we learned to create nodes in Node-Red. We must have knowledge of JavaScript and HTML for the same. Connecting Arduino with Node-Red is simple and requires the installation of Arduino node. Writing functions for Arduino in JavaScript is difficult compared to writing code in IDE. Overall, we learned methods to add more functionality to Node-Red.

# **Github Links:**
1. [Prerana](https://github.com/preranasam/IoT/wiki/ICP_7_Lesson_7)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)