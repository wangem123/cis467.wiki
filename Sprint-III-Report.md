# Sprint III Report
Prepared by: Vander Klipp, J; Vansteel, A; Wang, E

## Introduction
Our project involves creating a Convo2D Neural Network (CNN) to use in tandem with a chat program. The goal of the CNN is to recognize the emotion of the participants in the chat and transmit the emotion to the other member(s) to enhance communication while maintaining privacy without the need to show a webcam.

The CNN is built with the TensorFlow backend and the Keras library as the front end for building the model. It is trained on the KDEF dataset. The CNN is based on the Xception architecture comprising approximately 60,000 parameters for classification. The model can distinguish between the 7 basic emotions {"angry", "disgust", "fear", "happy", "sad", "suprise", "neutral"}.

The chat program will utilize a UDP client server to send and receive messages and information from the CNN. It will process snap-shot images from the webcam to be processed by the CNN and determine the best guess for emotion to transfer that information between clients. 

## Intended Progress
The goal for the networking and UI portion of the project for sprint III was to isolate an issue with multithreading that caused > 5 min startup time and poor performance on the networking demonstration. On the CNN front, the goal was to continue refining the models used in the program to produce the best and most accurate results possible.

## Progress Reflection
On the networking and UI side, the progress went as expected. With the problem clearly defined (poor performance) the solution came down to a long session of deconstructing the program to not use the UI, to see if it was the root of the problem, as some forums suggested that tkinter does not play nice with multithreading. The solution as suggested by Alex was to change the process from using multiple threads to using multiprocessing.

For the CNN, the progress has been relatively stagnant. Multiple iterations of training have not lead to any significant increase in accuracy for testing. This stage of working on a CNN is the most time consuming for small, incremental changes. Accuracy was improved by a marginal amount, but only increased to 58%. 

## Problems encountered

On the networking and UI side, once multiprocessing was enabled, race conditions showed that caused the UI to not be able to load the images to the surface, as it would access them when another process was writing, and break the process. The solution was using locks to avoid this problem.

The largest problem with the CNN for this sprint is the short time frame. Small incremental improvements can sometimes take a long time to find the right change. The short time frame of this sprint was the largest blocker to any improvements to the CNN.

## Projected Progress
For the final sprint, we will need to make the UI cleaner and make more sense to use. We would like to clean up the code and isolate the various functions back to their own files to be imported rather than having them all integrated in 1 single file.
The poster and presentation is also on the agenda.

## Burndown Chart
![](https://github.com/wangem123/cis467/blob/Sprint3/Screenshot%20from%202017-11-13%2015-23-23.png)

## Conclusion
The project is moving along at a good clip, and the functionality is mostly there, what is left to do is mostly cosmetic improvements and refinements for the final product. We are positioned well to complete this project and our goals that we set out for ourselves.