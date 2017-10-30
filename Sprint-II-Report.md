# Sprint II Report
Prepared by: Vander Klipp, J; Vansteel, A; Wang, E

## Introduction
Our project involves creating a Convo2D Neural Network (CNN) to use in tandem with a chat program. The goal of the CNN is to recognize the emotion of the participants in the chat and transmit the emotion to the other member(s) to enhance communication while maintaining privacy without the need to show a webcam.

The CNN is built with the TensorFlow backend and the Keras library as the front end for building the model. It is trained on the KDEF dataset. The CNN is based on the Xception architecture comprising approximately 60,000 parameters for classification. The model can distinguish between the 7 basic emotions {"angry", "disgust", "fear", "happy", "sad", "suprise", "neutral"}.

The chat program will utilize a UDP client server to send and receive messages and information from the CNN. It will process snap-shot images from the webcam to be processed by the CNN and determine the best guess for emotion to transfer that information between clients. 

## Intended Progress
The primary goal of Sprint II was to create the server and client chat system and integrate it with the GUI. The secondary goal was to continue training and improving the CNN model and begin implementing it within the system.

## Progress Reflection


Training a single CNN model would take about 24 hours. At this point changes could be made to the initial parameters or image processing function to try training a new model. To assess the model, a demo script was created to show the webcam and process the image while displaying the predicted emotion on the screen. The model would commonly get stuck on one emotion and would be slow to change emotions, or not pick up a new emotion at all. The model accuracy was able to achieve 85% training accuracy, but only 46% testing accuracy.

Kaggle, a website with datasets for competitions on the site, has the CSV for an old challenge containing the information for 28,709 image. This is the preliminary dataset for what is widely regarded as the best and most comprehensive dataset for human emotion. Switching to this dataset provided an increase to 94% on training data and 55% on testing for early models.

Our first attempt at integration resulted in a slow, but functional program for chat and emotional recognition. More careful organization of code to allow for easier interfacing will make progress smoother going forwards.

## Problems Encountered 

The largest problem when concerning the CNN models is the lack of available datasets to the public. All the well known ones are either not complete enough for training a model, outdated and no longer available, or gated behind requests for access due to privacy for the dataset participants. Obtaining access to a dataset can take weeks while waiting on a response, and this is assuming that the requests for access are still being monitored. Originally, a request for access was set for the new dataset found on Kaggel, but the full dataset is now only available for graduate level work. The challenge with the preliminary dataset on Kaggel is that it comes in a CSV format, and not a directory of images. So learning how to use the power of OpenCV to access the file and convert the pixel strings into images to work with the dataset was a hurdle. 
When integrating, we found that tkinter can be tricky with multithreaded programs, requiring lots of work to make different threads communicate, and causing a slowdown in the UI.  

## Projected Progress
Complete the integration with the client and server running the CNN model and displaying the emotion image. Work out Improve speed and responsiveness of UI.

## Burndown Chart
![Chart](https://github.com/wangem123/cis467/blob/master/Screenshot%20from%202017-10-30%2015-52-59.png)

We forgot to assign values to our tasks, resulting in the cliff.

## Conclusion
As a whole, our communication as a group is still improving, but we have made much better progress as a result of our communication. As well, the introduction of new elements to our project allowed us to spread out responsibilities to progress further. For the coming sprint we are positioned well to complete our goals and refine our project.
