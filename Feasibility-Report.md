# Embedded

### Overview

We are attempting to create a pseudo anonymous chat service which will allow two users to communicate with each other through text, and be able to see each other's emotional responses without needing to see each other's faces or hear voice via a dynamic avatar.

### Languages, Frameworks, Libraries, and APIs

We will be using python 3 for the project as it supports the libraries needed for networking and the neural network we will use. We will be using TFlearn, Keras, and Numpy to create our neural network. OpenCV is the library we will use for video and image processing and interfacing with the CNN. The standard socket library will suffice for our networking component. Since our GUI is simple and of minimal importance, we will use TKinter. 

### Code Repository Organization

Our repository will be organized into several feature branches for the networking, GUI, and CNN. There will be an SIT branch created for testing and integration. Lastly, the master branch will be the production branch, which will have only code that is tested and integrated from the SIT branch. Development branches will be pulled from their respective feature branches.

### Client/Server Organization 
<a href="https://ibb.co/nrBM4Q"><img src="https://preview.ibb.co/fe5QW5/clientserver.png" alt="clientserver" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>

Our system will have clients run the CNN to process images retrieved from webcam. The output will be sent periodically along with text messages to the server.The server will select an image corresponding with the appropriate emotion from the results received by the client. Finally the server will pass the message and image along to the receiving client.

### Protocols

Standard TCP and UDP protocols will be used for the networking portion of the project.

### Non-Trivial Requirements
* Map labels to images from corresponding directories for the data-set to train the CNN.
  * Obtain file name for image
  * Use RegeX to parse name and create a string with the file path to the labels
  * Read label file data to determine emtotion
* Pocess live image from webcam
  * Take _n_ snapshot images over a period of _x_ time
  * Send images through the CNN to get outputs
  * Use average of output to determine perceived emotion
* Handle neutral expression
  * Determine confidence level for each possible emotion the CNN selects
  * Create threshold of confidence for CNN output to be considered valid
  * Only display output if minimum requirement is met, otherwise display neutral emotion
### Division of Labor
* Work will be divided into small issues
* Anyone will be able to select and issue that they want to work on
* The goal is to only actively be working on one issue at a time
* Upon completion of issue, the issue will be moved to Code Review
* One of the other two team members will the review the code and let the developer know if it is good to merge
## Sprints
### Sprint 1
* Neural Network framework
* Dataset processing framework
### Sprint 2
* Chat Client framework
* First iteration of trained CNN model
### Sprint 3
* Completed chat client
* Working CNN model
* First iteration of emotion display between clients
### Final Product
* Completed display of emotion from other client
* Integration of model into chat client
