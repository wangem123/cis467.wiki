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

The general design of the server is to do minimal processing, and only serve as a go-between for the clients, so as to avoid a heavy load on the server provided many concurrent users.

Our server uses standard python UDP protocols to allow the user to declare a port number, and allow clients to connect. The server assigns clients with a random sequential id number on connecting, which is used to identify and connect to one another. The list of clients with their sockets and addresses are kept in a dictionary.

To handle the various commands that the clients may request (messages, sending emotions, asking for a list of clients, and quitting), the server makes use of several functions and custom headers to interpret the intent of each message. Each message recieved by the server is screened for a header message which determines the intent of the message. For example, a message with a header "lst" is interpreted as a request for a client list, and the server responds by sending the client a list of connected client ids.

### Client

The client serves as the coordinator for the interactions between the server, the GUI, and the CNN processing. To handle the multiple processes, it implements multiprocessing and shared queues to handle the transfer of data.

On startup of the client, queues are instantiated for each direction of communication between the server and the client, and the CNN and the client. due to limitations of the GUI, it is run as the main process on the client, and does not need a queue. afterwards, processes are spawned off for the server handler (for incoming messages), message handler (for outgoing messages), the CNN, and the GUI is instantiated last. 

The client uses the same headers on each message as the server, allowing for clear coordination of messaging between processes. The client's message handler pulls from the CNN queue and appends an "emo" header to the front, and sends it on to the server. The message queue also serves to take messages from the GUI, append appropriate headers, and send them on. 

The server handler takes incoming messages from the server and passes them on to the GUI along with their headers. It also serves as a useful stopping point for debugging possible issues.

### GUI
The GUI serves as the display for the user's webcam and the emoji of their partner, as well as the chat. It also allows the user to conveniently connect to another user.

The GUI uses the python pygame and tkinter libraries to construct a simple UI displaying the needed elements. Data from messages sent, connecting to other users, and the feed from the user are all sent to their respective queues to either be processed by the CNN or to be sent on through the client on to the server.

### Performance

Earlier Versions of the integrated project suffered from poor performance as the limitations of the GUI became apparent. The tkinter library is mandated to process on the main thread, and is not considered thread-safe. The main action loop for the window makes it function like a while loop and caused issues with multi-threading. The result was a < 5 minute startup time and poor responsiveness in the UI. 

The solution ended up being to use python's multiprocessing libraries and queues to distribute the load. This resulted in the application starting up in a few seconds and the UI being instantly responsive.

### Technical Growth 
The first area of technical growth was in the development of the CNN. Only one group member had any previous experience with creating a Neural Network, and the other two had none. This opened up the door for two members to get some experience, learn, and see how a network is created and trained. This was also an opportunity for all members to actually utilize a created model inside a working program. The initial model was a simple one, but as more research was done into the more complicated network models, the model being used is based on the framework for one of the more advanced model concepts used in real world applications. The evolution and understanding of the different layers and how they interact within a CNN is the first area of technical growth.
 
The second area of technical growth is less specific, and therefor, more applicable to any future project. This area is gaining the experience and beginning to train the skill of analyzing a job and breaking it down into a manageable project. This project started out as a high level goal with a little information on where to start and no information on what would happen in the middle of the project. Learning to deconstruct the projects, come up with goals, and achieve those goals would be the second area of technical growth that this project taught us. 

## Ethics Reflection 
* 1.01. Accept full responsibility for their own work
  * Any work found to have a flaw by another team mate would be corrected by the initial person after it was brought to their attention. 

* 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.
  * We were careful to make realistic goals for each sprint and for the project as a whole. Where we did not meet our expectations, we reevaluated and shifted.

* 3.07. Strive to fully understand the specifications for software on which they work.
  * Each library and technology we integrated was researched before implementation.

* 3.11. Ensure adequate documentation, including significant problems discovered and solutions adopted, for any project on which they work.
  * Created accurate sprint reports that documented problems encountered and steps taken to solve them. 

* 7.03. Credit fully the work of others and refrain from taking undue credit.
  * Credit done by individuals was given, and source material for CNN model is documented in the README.

* 7.08. In situations outside of their own areas of competence, call upon the opinions of other professionals who have competence in that area.
  * Read articles about methods used to create CNN by outside sources. Seek advice from Laurence and Dr. Kalafut to troubleshoot connection issue on GVSU network. 

* 8.02. Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.
  * Retooled the client to run with multiprocessing instead of threading to improve performance and reliability while loading the program. 

* 8.03. Improve their ability to produce accurate, informative, and well-written documentation.
  * Use the Sprint reports to document progress, errors encounters, and methods to resolve them.

## Teamwork Reflection

#### Joel Vander Klipp
Prior to this semester I had little experience integrating multiple different components of an application together as past group work has been all in one package. This semester forced me to learn about how to plan to put modular components together and make them work in tandem. Despite the fact that The resulting code was less than clean, it has made me consider design decisions and best practice for projects I will take on in the future.

Related to that, I learned a lot about project planning. Since this was larger in scope than anything I have taken on before, it helped me to learn about what good planning can do for a project, and how clear communication can be important to the success of the project.

### Alexander Vansteel
Initially I planned on using this project to gain more experience with AI and a more in-depth look into exactly how a CNN is constructed. I did gain this experience I was seeking, but I also gained some that I was not expecting. Prior to this project, my experience with code either involved one of two extremes. The first extreme is from the previous projects completed for classes. Small projects that only really required one file or all fit into a single folder. The other end of the spectrum was experience from work with huge existing code bases involving multiple modules from one code base and service calls to other modules. 

This project gave me experience setting up a multi module project and really made me think about how and why code is organised the way that it is. It gave me an appreciation for taking the time to plan out the bigger picture aspects of how the repository will be laid out. Having to go back through code and refactor it to improve organization can be an exponential pain. 

### Emily Wang
With no previous experience with CNNs or any kind of machine learning, I was excited to learn an entirely new field in Computer Science.  I underestimated the amount of research and reading necessary to understand CNNs.  This made progress seem nonexistent because I was constantly reading and trying to understand new concepts.  

However, since I have never started a project with so many different parts and so large, I have learned the necessities in planning when coding a large project.  With so many different modules, it made planning and organization a necessity.  Without it, the code started to become unmanageable.  This project has taught me how to plan for the future.  

## Conclusion
### Lessons learned

As a whole, our team gained valuable lessons in project management and planning as each of us described in our Teamwork Reflections. The whole of project planning and coordination was largely underestimated by our group, and caused headaches at the start of the semester. This has given us an appreciation of good design principles, and the necessity of organization, planning, and coordination.

### Major difficulties

The largest difficulty at the start of the project was finding a suitable dataset to train the CNN. Many of the available datasets out there are under tight regulations due to privacy issues. Many of the available datasets were lacking in a number of areas. Some were just not big enough for sufficient training. Others were not labeled or were missing labels. The missing labels was the main issue with the KDEF dataset. The most complete datasets outside the fer2013 were gated behind complicated request processes involving the legal department at the university were the dataset would be used, along with requirements that it only be used by graduate students. This causes problems setting back the planned progress of the first sprint. This was compounded by the fact that the core part of the project was centered around the CNN, and it did not have much room to begin working on the rest of the project till the base was there. 

### Things to do differently

Were we to go back and restart the project, we would begin with a far more structured approach. Our understanding of the technologies and how they may fit together as a whole were okay, but our lack of specific planning created challenges. We would create specific plans for each module, and define interfaces for each function prior to programming to ensure easier integration.

### Possible future enhancements

On a basic level, the UI is very rudimentary and could be reworked into something much more visually pleasing and effective. We could also implement an id system to better identify who you are connecting to. As well, the program is at the moment limited to only one-on-one connections, and could be expanded to group chats.

In the future, adding a voice option to the client would allow for the same kind of enhancement to a voice conversation as with the chat function. Additionally, a mobile application would fit much better into the current computing market. An app which would be able to access the front facing camera on a phone in place of the webcam with the same, or better, chat functionally would be able to have increased demand in the market compared to a chat program for a computer. Being able to link the computer version to the phone version would also allow for further reach into the marketplace. The issue with this would be the computing power required to have the model analyse the images in an efficient manner.