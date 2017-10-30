# Sprint II Report
Prepared by: Vander Klipp, J; Vansteel, A; Wang, E

## Introduction
Our project involves creating a Convo2D Neural Network (CNN) to use in tandem with a chat program. The goal of the CNN is to recognize the emotion of the participants in the chat and transmit the emotion to the other member(s) to enhance communication while maintaining privacy without the need to show a webcam.

The CNN is built with the TensorFlow backend and the Keras library as the front end for building the model. It is trained on the KDEF dataset. The CNN is based on the Xception architecture comprising approximately 60,000 parameters for classification. The model can distinguish between the 7 basic emotions {"angry", "disgust", "fear", "happy", "sad", "suprise", "neutral"}.

The chat program will utilize a UDP client server to send and receive messages and information from the CNN. It will process snap-shot images from the webcam to be processed by the CNN and determine the best guess for emotion to transfer that information between clients. 

## Intended Progress


## Progress Reflection


## Problems Encountered 


## Projected Progress


## Conclusion
