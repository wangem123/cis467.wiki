## Abstract
EmoChat is a pseudo-anonymous chat program that seeks to enhance instant messaging by providing a confidential display of the current emotion of the other member in the chat. A server is used to manage the connections between the client. Each client has a Graphical User Interface (GUI) for users to interact with the program and each other. The client accesses the webcam and processes the images to provide real time analysis and prediction for which of the seven basic emotions is currently being displayed. 

## Introduction
It is surmised that approximately 55% of communication between humans is comprised of non-verbal queues based on body language and facial expression. With the invention of the phone, communication between two people changed with the loss of visual information from facial expressions and posture. The prevalence of chat programs and the rise of texting starting in the late 1990s and early 2000s began the introduction of a new style of communication, but further removed the connotations and subtle vocal inflections. This new style of communication brought about phrases such as 'lol' and emojies as people sough to convey the missing context and express emotion via chat and text.

A major flaw in the ways that people convey emotion through chat programs is the limitation of only showing the emotion they want to show and not the ever changing expressions that can pass over a person's face. The creation of Skype, Hangouts, and FaceTime can address this with video chat and conferences. But what if someone does not wish to display their face to the other person in chat? This is where EmoChat seeks to bridge the gap.

EmoChat is a program which seeks to enhance simple chat by sharing the current facial expression of the person you are chatting with in real-time represented by an emoji. It seeks to enhance the conversation by sharing an idea of each other's emotional state without needing show the user's face. This can allow for the extra level of anonymity while adding the benefit of lower data consumption compared to sharing the real time image from a webcam.

A server will host the conversation between two clients. Each client will run the chat program with a GUI to provide a better user experience than terminal output. The chat program will access the user's webcam and process the images in real time, sending them through a Conv2D Neural Network (CNN). The CNN model will analyse the images over a period of time and send a prediction for the most likely emotion expressed on the users face. The 7 basic emotions the CNN can predict are: angry, disgust, fear, happy, neutral, sad, and surprise. The emotional output is then sent across the server to the other client, independently of any messages, where the corresponding emoji will be displayed in the client. 

# EmoChat
### Dataset
The CNN model was trained on two datasets. The first dataset for early iterations of the CNN was the Karolinska Directed Emotional Faces (KDEF) and the second for the current version of the model is the Facial Expression Regonition Challenge (fer2013) dataset from Kaggel.

The KDEF dataset is a set of totally 4900 pictures of human facial expressions of emotion. The material was developed in 1998 by Daniel Lundqvist, Anders Flykt and Professor Arne Öhman at Karolinska Institutet, Department of Clinical Neuroscience, Section of Psychology, Stockholm, Sweden. The set contains 70 individuals, each displaying 7 different emotional expressions, each expression being photographed (twice) from 5 different angles. This set provided a starting point for developing a working model and created a starting point for expanding the rest of the product. However, the small size and only two models did not provide enough depth to train an effective model. 

The fer2013 dataset consists of 28,709 examples, and was prepared by Pierre-Luc Carrier and Aaron Courville, as part of an ongoing research project. The data consists of 48x48 pixel grayscale images of faces. The faces have been automatically registered so that the face is more or less centered and occupies about the same amount of space in each image. This dataset is significantly more robust. The number of participants created a greater diversity for the model to recognize more faces and provide significantly better results. 

### Conv2D Neural Network
The initial model for the CNN was based on the work of the Virtual Geometry Group. The VGG model is comprised of three Conv2D layers followed by a MaxPooling layer. This pattern is repeated three times, looking at increasingly larger portions of the image with smaller steps. Finally, the a Flatten layer, followed by a Dense layer, a MaxDropout layer, and the final Dense layer to get the possible outputs of the model down to the possible 7 are added at the end. While this model was able to be trained and used, it was lacking in accuracy and, most importantly, speed for real time processing. 

The current model is based on the Xception model, which is an improvement over the Inception CNN model in terms of speed to facilitate the real time processing speed required for the program. The Xception model starts with a Conv2D, BatchNormalization, and Activation layers, which are repeated once. It then moves into repeating module sequence four times. 

Each module doubles the size of image segment being analysed. The modules create a residual layer looking at the input from the previous segment comprised of a Conv2D and BatchNormalization layer. The main part of the module goes through a sequence of SeparableConv2D, BatchNormalization, Activation, SeparableConv2D, BatchNormalization, MaxPooling. This is then has the residual added to the end before continuing to the next module. Finally, a Conv2D layer is used to reduce the outputs to the required 7 for the different emotions, followed by a GlobalAveragePooling layer, and the final Activation layer to end the model. 

Changing to the Xception model created a significant increase in both accuracy and performance. The final accuracy for training data is 66% and 58% on the testing data. The current standard for training data is around the 65% mark. To increase the accuracy while the program is running, an array is created to hold a sequence of outputs from the CNN. The array is then analysed and the most common output is then chosen as the prediction to report and send across the network. This allows for variance and incorrect predictions to be ignored and increases the likelihood of accurate predictions.

### Server

// describe the server and what it does

### Client

// describe the client and what it does

### GUI

// describe the GUI

### Performance

// talk about the incredibly slow performance and start up time with threading and how multiprocessing fixed that

### Technical Growth // two areas

## Ethics Reflection 
// give a brief and clear comment on how your team addressed that item, or how that item influenced the team during the development of the project
* 1.01. Accept full responsibility for their own work

* 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

* 3.07. Strive to fully understand the specifications for software on which they work.

* 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

* 7.03. Credit fully the work of others and refrain from taking undue credit.

* 7.08. In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.

* 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

* 8.03. Improve their ability to produce accurate, informative, and well-written documentation.
## Teamwork Reflection
// How have you grown as professionals in your ability to work on a team?
### Joel Vander Klipp

### Alexander Vansteel

### Emily Wang

## Conclusion
### Lessons learned



### Major difficulties

The largest difficulty at the start of the project was finding a suitable dataset to train the CNN. Many of the available datasets out there are under tight regulations due to privacy issues. Many of the available datasets were lacking in a number of areas. Some were just not big enough for sufficient training. Others were not labeled or were missing labels. The missing labels was the main issue with the KDEF dataset. The most complete datasets outside the fer2013 were gated behind complicated request processes involving the legal department at the university were the dataset would be used, along with requirements that it only be used by graduate students. This causes problems setting back the planned progress of the first sprint. This was compounded by the fact that the core part of the project was centered around the CNN, and it did not have much room to begin working on the rest of the project till the base was there. 

### Things to do differently



### Possible future enhancements

In the future, adding a voice option to the client would allow for the same kind of enhancement to a voice conversation as with the chat function. Additionally, a mobile application would fit much better into the current computing market. An app which would be able to access the front facing camera on a phone in place of the webcam with the same, or better, chat functionally would be able to have increased demand in the market compared to a chat program for a computer. Being able to link the computer version to the phone version would also allow for further reach into the marketplace. The issue with this would be the computing power required to have the model analyse the images in an efficient manor.

### Keys for success



### Things we wish we had known