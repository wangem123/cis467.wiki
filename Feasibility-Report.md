# Embedded
### Language
* Python3
### Frameworks/API
* Keras
* TFLearn
* OpenCV
* Numpy
* Pandas
* Socket
### Repo Organization
* The master branch will be the final production branch
* A SIT branch will be created for testing and integration
* Each feature will have its own branch
* Development branches will be pulled from the feature branch
### Client/Server Organization 
<a href="https://ibb.co/nrBM4Q"><img src="https://preview.ibb.co/fe5QW5/clientserver.png" alt="clientserver" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>
* Client1 runs CNN to process images retrieved from webcam
* Client1 sends CNN output along with message to server
* Server selects image based on input from Client1
* Server sends message and image to Client2
* Client2 receives message and image
### Protocols
* Standard TCP and UDP protocols will be used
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
