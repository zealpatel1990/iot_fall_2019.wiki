# Introduction:
In this ICP we had to record different heartbeat sounds using a digital stethoscope and using machine learning to train the model to detect the type of disease based on the pattern of the heartbeat. But, since this was a lengthy task, we had to first do audio classification using Python Deep Learning. Python Code must be able to classify different environmental sounds like Dog, Rooster, Rain, etc.

# Objectives:
1. Audio classification by converting .wav file (sound) to .png file (image).
2. Training audio model with Esc10 dataset. This is sub-set of the Environmental Sound Classification dataset.
3. Achieving accuracy by more than 60% to classify the sound.

# Approaches/Methods:
Our approach was to make our own model and train it but we were getting low accuracy. Hence, we decided to use vgg19 model and train it. 

# Workflow:
1. We used google collab for developing Python code.
2. Import PyTorch library.
3. We Converted the .wav files into .png files in order to get their spectrograms. We saved the spectrograms of 10 different classes in 10 different folders. 
4. We used vgg19 as our model because the model which we created was giving very poor accuracy.
5. We used torch data loader to load images and create datasets. 
6. We trained our models on the datasets by calculating loss and doing Back-Propagation. 
7. We tested our output using the validation dataset.

## Algorithm
1. Read the .wav file
2. Load the datasets with ImageFolder
3. Using the image datasets and the trainforms, define the dataloaders
4. Set GPU
5. Send Model to GPU
6. Calculate loss

# Output:
![Accuracy](https://i.ibb.co/6Wf8PGK/Output-M2icp2.jpg)

# Parameters:
Maximum accuracy achieved = 87%
Minimum accuracy achieved = 25% 

# Video:
[Audio_Classification](https://www.youtube.com/watch?v=ONeNDW4SS54)

# Evaluation and Discussion:
Since machine learning and deep learning was a new area for us, most of the time was spent in learning the concepts and process to train the models. Once, that was achieved, we were struggling with the validation percentage when the classes were increased to 10. Hence, we used the "vgg19" and trained the model.

# Conclusion:
In this ICP, we learned audio classification using deep learning. The audio classification was challenging as we had to convert audio into a spectrogram and apply deep learning algorithms on spectrogram images. We achieved the best accuracy (87%) for certain classes but 1-2 classes gave 50% accuracy.

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)