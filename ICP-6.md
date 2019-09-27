# **Introduction:**
This lab introduced various function nodes like Switch, Change, Range, RBE, and input/output nodes related to WebSocket, HTML, and MQTT. 
1. Switch node is like an if-else statement, it will send output to the respective payload according to the set condition.
2. Change node will change the input to the output set in the Change Node.
3. Range Node will change the range of the input values. It can be used to scale up or scale down values.
4. RBE Node will give output only if it is different from the previous input. You can set the tolerance for the same. In the demo, you will see that when the value is greater than 10% of the previous value, it will display in the payload.
5. HTTP is the transfer protocol to transfer webpages from server to browser and HTML is the language that converts normal text to hypertext.
6. WebSocket is a full-duplex communication protocol that works on a single TCP connection. 
7. MQTT is a lightweight protocol for connecting sensors over the internet.   

# **Objectives:**
1. To provide demos of function nodes like Switch, Change, Range, RBE, and input/output nodes related to WebSocket, HTML, and MQTT.
2. To combine all the flows and create a useable flow.

# **Approaches/Methods:**
Our approach was to execute the examples step by step. First, we started with the Switch function using Random Number generator, then we created flow for Change and RBE. Flows for HTML, WebSocket and MQTT followed. MOTT setup was lengthy and required a lot of installations. We then, created videos for each demo and then proceeded with the combined flow.

# **Workflow:**
## Switch:
1. Pull out a inject node, Switch function node, General function node, 4 debug nodes.
2. Configure the inject node as a timestamp.
3. Take a function node to edit and type a JavaScript code to generate a random number. Connect this node to the Switch Node.
4. In Switch Node set the conditions you require. We have used < 50, = 50, > 50. Connect the respective payloads to the switch output. 
5. Deploy the code and activate the inject node to get the output in the debug window. 

## Change:
1. Pull the inject node and set it to string mode. Type the required string. For.eg. "Hello"
2. Take a Change Function node, In payload, add the string that you want in the output. For. eg. "Good Morning".
3. Connect the debug node at the end. Deploy the flow and check the output.
4. You will see the string has changed from Hello to Good Morning.

## Range:
1. Add 3 input nodes with some numeric values.
2. Place a Range node, and connect debug node to it.
3. In Range node, set the map input range to result range. 
4. Deploy the flow and check the output. Numbers in the input range will be scaled to the output range. 

## RBE:
1. Place a timestamp and a random number generator function as in switch function.
2. Pull an RBE function and set it to "block if the value is greater than" in the mode tab. Set any percent value.
3. Deploy the code and activate the inject. It will block the values for which the difference is less than 50% of the previous value and only display values greater than 50%.

## HTTP:
1. Place an HTTP input node and the HTTP output node. Configure the input node to set the URL for Webpage.
2. Add a template function node to input and write the HTML code to create "Hello Roos IOT World" as a header.
3. Place output HTTP node. After, deploying code, open browser window, and type http://localhost:1880/typeURL.
4. The webpage is created.

## WebSocket:
1. Place input and output WebSocket nodes.
2. Connect the inject node to input and debug node to output WebSocket node.
3. Select the "Connect to" option and type URL of a public WebSocket tester link https://www.websocket.org/echo.html to test the connection.
4. Check the output in the debug window.

## MQTT
1. Place inject node, input MQTT node, output MQTT Node and debug node.
2. MQTT requires a broker and an MQTT Client. Install Hivemq broker. Installation of Hivemq is an arduous task. It requires Java (JRE) 11+ version. Complete all the installations.
3. For MQTT Client, install any client. We installed the MQTT.fx client. Configure the client.
4. From the installation folder of Hivemq, run the "run.bat" file. This will activate the broker.
5. Configure the inject node to string. Setting the "Topic" of the input node is critical in MQTT. Create a folder  structure "iot/icp5" in "Topic". Type the required string. 
6. In the MQTT output node, set the server address as 127.0.0.1:1883, which is the broker address and port number.
7. Once the client and broker are active, MQTT gets connected after deploying the flow.

# **Flow Diagram:**
1. Switch Node 

![SwitchNode](https://i.ibb.co/58fLrfq/Random-number-generator.png)

2. Change Node 

![ChangeNode](https://i.ibb.co/92SVynR/Change-Node-Demo.png)

3. Range Node 

![RangeDemo](https://i.ibb.co/JpXk4h2/Range-Demo2.png)

4. RBE Node Demo

![RBE](https://i.ibb.co/0mDF0TM/RBE-demo.png)

5. HTTP Node Demo

![HTTP](https://i.ibb.co/B4bfYfx/HTTP-Demo.png)
![HTTP_file](https://i.ibb.co/6twKhD9/HTTP-image-file-Flow.png)

6. WebSocket Demo

![WebSocket](https://i.ibb.co/yPjpfrN/Web-Socket-Demo.png)

7. MQTT Demo

![MQTT](https://i.ibb.co/26G349Q/MQTT-flow.png)


# **Parameters:**
All the parameters are mentioned in the video and flow diagrams.

# **Video:**
1. Demo of the Switch Function and Change Node Function

   [Switch_Node_Change_Node](https://youtu.be/nM7kBdDlA3Q)
2. Demo of Range Function

   [Range_Demo](https://youtu.be/GSaech2ZHOM)
3. Demo of RBE Function

   [RBE](https://youtu.be/JLnAp-iMZiY)
4. Demo of HTTP Input-Output Nodes

   [HTTP](https://www.youtube.com/watch?v=P2qQmorNchk)
5. Demo of WebSocket input output

   [WebSocket](https://youtu.be/9ddPvLPKv2g)
6. Demo of MQTT with Hivemq broker and MQTT.fx client
   
   [MQTT](https://youtu.be/i9E5cUeW0f0)
   
# **Evaluation and Discussion:**
The MQTT connection was difficult as it required installations of 2-3 software. It required JAVA 11+ and an MQTT broker and a client. Configuring the "Topic" was confusing but later we figured out the correct method.

# **Conclusion:**
From this lab, we learned various nodes of Node-Red. The MQTT initial setup was difficult but ultimately was a good learning experience. We learned to configure the WebSocket and create HTTP page with Node-red along with the Switch, Range and Change function nodes.