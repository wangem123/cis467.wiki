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
### Server
### Client
### GUI
### Performance
### Security
### Technical Growth // two areas

## Ethics Reflection
* 1.01. Accept full responsibility for their own work

* 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.

* 3.07. Strive to fully understand the specifications for software on which they work.

* 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.

* 7.03. Credit fully the work of others and refrain from taking undue credit.

* 7.08. In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.

* 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.

* 8.03. Improve their ability to produce accurate, informative, and well-written documentation.
## Teamwork Reflection

### Joel Vander Klipp

### Alexander Vansteel

### Emily Wang

## Conclusion
### Lessons learned
### Major difficulties
### Things to do differently
### Possible future enhancements
### Keys for success
### Things we wish we had known