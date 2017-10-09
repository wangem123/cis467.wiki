# Sprint I Report
Prepared by: Vander Klipp, J; Vansteel, A; Wang, E

## Introduction
Our project involves creating a Convo2D Neural Network (CNN) to use in tandem with a chat program. The goal of the CNN is to recognize the emotion of the participants in the chat and transmit the emotion to the other member(s) to enhance communication while maintaining privacy without the need to show a webcam.

The CNN is built with the TensorFlow backend and the Keras library as the front end for building the model. It is trained on the KDEF dataset. The CNN is based on the Xception architecture comprising approximately 60,000 parameters for classification. The model can distinguish between the 7 basic emotions {"angry", "disgust", "fear", "happy", "sad", "suprise", "neutral"}.

The chat program will utilize a UDP client server to send and receive messages and information from the CNN. It will process snap-shot images from the webcam to be processed by the CNN and determine the best guess for emotion to transfer that information between clients. 

## Intended Progress
The main goal of Sprint I was to create the CNN and begin training basic models for detection. The main objectives for this involved creating the model for the CNN, accessing the images in the dataset, obtaining the label information from the image file name, and adding pre-processing to the image for analysis by the CNN.

Secondary goals for Sprint I included starting on creating the UDP client and server and creating the framework to access the webcam to take pictures for the CNN. 

## Progress Reflection
The progress to create the CNN started off slowly. Keras is both similar, and very different, to the front end framework TFLearn used previously. Time was spent reading the documentation and looking at examples listed in the documentation to understand how the network was built in Keras. Research into different architectures was the next step and exploring their implementations. The first architecture created was a simple one base on three sets of three Convo2d layers. Further research yielded the Xception architecture, which has been proven to be significantly faster and able to process real time images.

Creating the training and testing sets from the dataset proved to be the most difficult part. Looking deeper into the dataset showed that the information for the set was incomplete and would not lead to sufficient images for training the model. A new dataset was found that offered a more complete catalog of images with better labels. The new dataset was able to be used to create the numpy 2D array of images and labels for training the model.

## Problems Encountered 
The first problem encountered was the problem with the dataset. The way the images were labeled in the set did provide enough viable images to train the model. A new dataset was found, though it also has issues with a limited number of participants in the set. Now that a working model is available, some extra time can be devoted to finding a better dataset if the training does not provide a model with high enough accuracy.

## Projected Progress
Now that there is a working model, progress will be shifted towards creating the UDP client and server. The secondary area of focus will be accessing the webcam with OpenCV and analyzing the information from the webcam with the CNN. 

The goal for the next sprint is to create an MVP chat client as well as show access to the webcam being fed through the CNN model and predicting the emotion. 

## Conclusion
Overall good progress has been made. The steel thread of the entire project is the CNN model. Now that the there is a working thread to base the other aspects of the project on, more focus can be placed on creating the framework for the rest of the product. 