# Introduction:
This ICP was an introduction to machine learning applications using OpenCV and Python with Raspberry Pi. Identifying objects and classifying them into the mentioned category. OpenCV is an open-source library used for real-time image processing and computer vision. OpenCV can be used with Python 

# Objectives:
Our objective of ICP is to use OpenCV for object detection and classification on Raspberry Pi. Understanding the usage of trained models with Python is the main aim of the ICP.

# Approaches/Methods:
Our approach was to first install the OS on raspberry Pi and Configure it to use WiFi. Install Python 2.7 and OpenCV in it.
Then write a script to detect and classify the object.

# Workflow:
1. The first step was to install Python 2.7 and the Pip package manager for Python. For Pip, Download "get-pip.py" script and open command prompt from the folder where this file is placed. 
2. Run "python get-pip.py" command to install pip. 
2. Setting the environment variable and system variable for Python and Pip is very important for the commands to run from any location in the command prompt window. This step is only when you are performing from Windows' command prompt.
3. Pip is already installed with Rasbian O.S. Enter the directory where python is installed in Raspberry Pi. Install the OpenCV with the command "pip install opencv-contrib-python".
4. Write a script to identify objects like chairs, sofa, and persons as per the trained model.
5. We will be classifying images and detecting objects by a bounding box.
6. The script will take video from the camera as a real-time input. It will then load the model 'MobileNetSSD_deploy.caffemodel'. OpenCV’s "dnn" module is used to load a pre-trained object detection network.
7. Pass the BLOB (Binary Large OBject which refers to a group of connected pixels in a binary image) through the network to obtain predictions and detections.
8. It will calculate the confidence level after detecting the shape. It will discard predictions with a low confidence level.
9. Later, the x, y coordinates of the bounding box of the object are computed.
10. Save the script with the extension ".py". In the terminal window, enter the directory where the script is placed. Run the script by typing "python script_name.py"
11. The script runs continuously and the camera is activated. The output window will display the object category and the rectangular box will detect the object. 
  
# Output:
1. Output 1 

![op1](https://i.ibb.co/Ny4s9tP/output1.png)

2. Output 2 

![op2](https://i.ibb.co/S3fpfDP/output2.png)

# Parameters:
The tools used are
1. Raspberry Pi with Rasbian OS
2. Python and pip
3. OpenCV
4. Camera

# Video:
[ObjectDetection](https://youtu.be/B-TtkWhoVNc)

# Evaluation and Discussion:
Writing a script from scratch was not feasible. Initially, we were facing issues with OpenCV as there were two versions of Python. Later, we uninstalled one and kept only 2.7 version of Python.  

# Conclusion:
Through this ICP part 1, we learned how to install Rapbian, setup raspberry Pi and use OpenCV with Python on it for object detection and classification.

# **Github Links:**
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_1_Lesson_1)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)
