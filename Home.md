# Project
# On
# Facial Emotion Recognition

## Abstraction Of the Project

A key step in the humanization of robotics is the ability to classify the emotion of the human operator. The problem of automatic recognition of facial expressions is still an ongoing research and it relies on advancements in Image Processing and Computer Vision techniques.
In this report, we present a design of an artificially intelligent system capable of emotion recognition through facial expressions. The neural network architecture is customized, trained and subjected to various classification tasks after which the best performing network is further optimized. The applicability of the final model is portrayed in a live video application that can instantaneously return the emotion of the user. This project proposes an automatic facial expression recognition system, capable of distinguishing the six universal emotions: disgust, anger, fear, happiness, sadness, and surprise. It is designed to be person-independent and tailored only for real-time scenarios.
        

Contents


Acknowledgments

Contents   

List of Figures

List Of Tables

Abbreviations   

1    Introduction

      1.1  Problem outline
      1.2  Proposed solution
      1.3  Aims and deliverables 
      1.4  Report structure

2    Literature survey

     2.1   Chapter overview
     2.2   Universal emotions and benchmark systems
     2.3    Facial Emotion Recognition Systems
              2.3.1   Characteristics of an ideal system
              2.3.2   Current state-of-the-art approaches


3   Requirements

    3.1  Chapter Overview
    3.2  Requirements Elicitation
           3.2.1  Functional and Non functional
           3.2.2  Purpose
           3.2.3  Documentation Conventions
           3.2.4  Intended Audience and Reading Suggestions
           3.2.5  Product Scope
    3.3  Overall Description
           3.3.1  Product Perspective
           3.3.2  Product Functions
           3.3.3  User classes and characteristics
           3.3.4  Operating Environment
           3.3.5  Design and Implementations Constraints
           3.3.6  User Documentation
           3.3.7  Assumptions and Dependencies
    3.4  Use case Diagram
    3.5  Other Non-Functional Requirements
           3.5.1  Performance Requirements
           3.5.2  Safety Requirements 
           3.5.3  Software Quality Attributes 
    3.6  Other requirements

4   Design
     4.1  Chapter overview
     4.2  Design Methodologies
     4.3 Architecture Design
     4.4 Interface design

5  Implementation
    5.1 Chapter Overview
    5.2 Implementation Tools
    5.3 Dataset-Cohn-Kanade Dataset
    5.4 Description of Methodology
    5.5 Theory Of face Detection Classifiers

6  Testing and Evaluation of result

7  Conclusions


Bibliography


List of Figures



3.1     Use case diagram

4.1     System architecture

5.1     Dataset examples

5.2     System modules

5.3     Haar-like features

5.4     Extracted area for the face

5.5     LBP operator

5.6     Face division design

5.7     Methods for partitioning the face
 























List of tables



                3.1    System  requirements 

                5.1    Dataset and emotion distribution

                6.1    Confusion Matrix Format

                6.2    Confusion Matrix result  



















Abbreviations



   



                              FER     Facial Emotion Recognition

                              LBP     Local Binary Patterns

                              NN       Neural Networks

                              CNN     Convolutional Neural Network

                              FACS    Facial Action Coding System
  
                              GUI      Graphic User Interface


















‘
Chapter 1

Introduction

1.1 Problem Outline


Expression of feelings through facial emotions was an object of interest since the time of Aristotle. This topic grew only after 1960, when a list of universal emotions was established and several parameterized systems were proposed, o asses them. Facilitated by advances in Machine Learning and Computer Vision, the idea of building automated recognition systems has received a lot of attention from the Computer Science area.

One of the pioneers of understanding communication, Prof. Albert Mehrabian, has concluded in his study, that in face-to-face communication, emotions are transmitted in the proportion of 55% through facial expressions. That means that if the computer could capture and understand the emotions of its ”interlocutor”, communication would be more natural and appropriate, especially if we think of scenarios where a computer would play the role of a tutor.

Developing such Facial Emotion Recognition system (also referred to as an FER system) is not a trivial task, due to the high variability of data. Images are represented under various conditions such as resolution, quality, illumination or size. All these constraints have to be taken into consideration for selecting appropriate methods, in order to deliver a system that is robust, person-independent and that ideally works in real time scenarios.








An even more advanced development in this field is emotion recognition. In addition to only identifying faces, the computer uses the arrangement and shape of e.g. eyebrows and lips to determine the facial expression and hence the emotion of a person. One possible application for this lies in the area of surveillance and behavioral analysis by law enforcement. Furthermore, such techniques are used in digital cameras to automatically take pictures when the user smiles. However, the most promising applications involve the humanization of artificially intelligent systems. If computers are able to keep track of the mental state of the user, robots can react upon this and behave appropriately.Emotion Recognition, therefore, plays a key role in improving human-machine interaction.




1.2 Proposed solution


This report proposes a system capable of performing automatic recognition of seven emotions, considered to be universal across cultures: disgust, anger, fear, happiness, sadness, neutral and surprise. Such system would analyze the image of a face and produce a calculated prediction of the expression.

The approach integrates a module for automatic face detection, by using one of the most popular algorithms for such task, known as Viola-Jones. Given the extracted face, the system extracts discriminant features with a method chosen for its robustness to illumination changes and speed of computation. Lastly, the solution performs expression classification by incorporating the widely used Machine Learning model called Convolutional Neural Network, which is trained on a standard dataset of faces with emotion.





1.3  Aims and deliverables

The main goal of this project is researching existing methods for performing automatic
facial expression recognition. This is enforced by developing a system which is capable
of classifying an image into one of the seven basic emotions.


The project should deliver a face detection mechanism, a scheme for feature extraction, a trained classifier and an Interface that provides user access to the system’s functionality.



1.4 Report structure 

The report is structured into 7 chapters, which start by introducing the current problem and existing solutions, followed with describing the design and implementation of the proposed system and concluding with an analysis of results and some final remarks.

In this report, we propose an implement a general convolutional neural network (CNN) building framework for designing real-time CNN. We validate our models by creating a real-time vision system which accomplishes the tasks of face detection, gender classification, and emotion classification
simultaneously in one blended step using our proposed CNN architecture.










These are organized as follows:


### Chapter 1: Introduces the problem and the proposed solution.

### Chapter 2: Provides a literature survey and background information on the existing approaches. 

### Chapter 3: Presents the requirements elicitation and the system’s use case diagram. 

### Chapter 4: Outlines the design technique and how it has been applied to the system’s architecture and user interface. 

### Chapter 5: Describes the implementation tools, the dataset, and the development process. It also presents a brief system walk-through and the prototypic stages.

### Chapter 6: Outlines the methods used for testing and presents an analysis of the results.
 
### Chapter 7: Summaries the project’s achievements, challenges and illustrates future improvements.


Chapter 2



Literature survey

2.1 Chapter overview

This chapter starts by presenting a brief overview of the studies made on facial emotions. It then continues from a technological perspective, presenting the characteristics of the ideal automatic FER system and the techniques that are used in literature.


2.2 Universal emotions and benchmark systems 

Fundamental studies on this topic can be traced back to the 17th century, but the most significant contribution for today’s research was the influential work of Charles Darwin. He sought to understand the evolution of facial expressions and outlined that universality of a certain set of expressions does exist across all humans, regardless of race. After 1960, Darwin’s writings were rediscovered and the focus shifted to the idea of universality. Silvan Tomkins provided an initial list of the so-called ”basic” emotions, which inspired many researchers of the psychology community, especially Paul Ekman, a pioneer in this field. His work represents nowadays a significant milestone in the study of human emotions and forms the basis of modern facial expression recognizers. Paul Ekman and his colleagues conducted numerous cross-cultural studies on non-verbal communication and especially on facial expressions. His findings lead to defining six
categories of emotions, considered to be universal: happiness, sadness, anger, disgust, fear, and surprise. 

Towards the end of the 20th century, researchers from the fields of computer science, robotics, and computer graphics started to gain interest in constructing systems that could automate recognize human emotion.


Benchmark parameterized systems

For classifying facial emotions, researchers used to rely on observers, but the reliability of the results was seriously questioned, as each person has their own interpretation. In trying to overcome this problem, in 1977, Ekman et al have proposed a parameterized system, known as FACS (Facial Action Coding System), which became one of the best-known studies on facial activity. This scheme labels movements of facial muscles, under the term of Action Units, which can be either independent or dependent on one another. Using this framework, facial expressions are defined as being a combination of variables such Action Units, providing a more reliable methodology for emotion classification. 


A similar system, developed by the MPEF-4 group, is the Facial Action Parameters, or FAP, which takes into account facial movements. The idea behind it relies on defining feature points on a face that is in a neural state. With this as a starting point, any deformation from the original state and its magnitude is captured as a FAP parameter.


2.3 Facial Expression Recognition Systems
Research on automatic facial expression recognition systems was initiated by Suwa et al. (1978), but the lack of robust face detection and tracking algorithms lead to no progress. After 1990, when advances in Computer Vision and Image Processing were made, numerous studies on such systems have emerged and a large variety of solutions have been proposed. All approaches in recognition systems, based on 


images are mainly composed of three steps: detection of the region of interest, extraction of features and classification. In the context of FER systems, we are interested in detecting or tracking the face, deriving relevant characteristics and applying fitting classification algorithms, in order to get a reliable emotion prediction.

Once the face is successfully captured, it has to be effectively processed to extracted meaningful properties. However, this process does not have a perfect solution for any given image, because face detection is sensitive to scale, orientation and changes in illumination. Also, occluding elements, such as hair or sunglasses, makes the problem even more challenging.


2.3.1 Characteristics of an ideal system 

Us humans, we find it trivial to look at an image and immediately identify faces, recognize them or even distinguish between some of the emotions. Researches have been trying to mimic the way our visual system works and to format characteristics of an ideal automatic FER system. The following properties summaries the list provided by Tian et al.

• work in real time scenarios, with any type of images (static or video)
• detect faces regardless of orientation, resolution, occluding elements 
• be invariant to changes in illumination conditions 
• be person independent, as well as invariant to genre or age 
• ability to recognize both posed or spontaneous expressions



2.3.2 Current state-of-the-art approaches 
As briefly mentioned before, an automatic FER system is composed of three major components. According to Pantic [14], depending on the type of images that are being used, we can talk about extracting the facial information as ”localizing the face and its features”, in the context of static images, and ”tracking the face and its features” for videos.
     
     1. Face detection algorithms: For solving the first step, which is face identification, various methods have been proposed. In the case of static images, the most commonly used technique is called Viola-Jones, which achieves fast and reliable detection for frontal faces. Face detection algorithms For solving the first step, which is face identification, various methods have been proposed. In the case of static images, the most commonly used technique is called Viola-Jones, which achieves fast and reliable detection for frontal faces.

   
    2. Feature extraction algorithms: The next and most important step is feature extraction, which can determine the performance, efficiency, and scalability of the system. The main goal is mapping the face pixels into a higher level representation, in order to capture the most relevant properties of the image and reduce the dimension of data. There are three types of approaches that appear in the literature, which depend on data and goal of the system.

      (a) Firstly, geometric or feature based techniques are concerned with identifying specific areas or landmarks of the face.

       (b) The second approach does not treat the face as individual parts, but analyses the face as a whole. These are known as appearance or holistic methods.

       (c) There is also a third approach, perhaps the best in tackling feature extraction, which consists of a combination of the previous methods, usually known in the literature as hybrid techniques. 





3. Classification algorithms 

Once a higher representation of the face is obtained, a classification process is applied. A set of faces and their corresponding labels are fed into a classifier, which upon training, it learns and predicts the emotion class for a new face. There is a large variety of classifiers that are used in literature, and choosing which one to use depends on criteria, such as type and size of data, computational complexity, the importance of robustness and overall outcome. 

The Cascade Classifier

The cascade classifier consists of a list of stages, where each stage consists of a list of weak learners. The system detects objects in question by moving a window over the image. Each stage of the classifier labels the specific region defined by the current location of the window as either positive or negative – positive meaning that an object was found or negative means that the specified object was not found in the image. If the labeling yields a negative result, then the classification of this specific region is hereby complete and the location of the window is moved to the next location. If the labeling gives a positive result, then the region moves off to the next stage of classification. The classifier yields a final verdict of positive, when all the stages, including the last one, yield a result, saying that the object is found in the image.














Chapter 3

Requirements

3.1 Chapter overview 
This chapter presents the first step taken to create the proposed system, which is focused on understanding what it is expected from the system, who are the stakeholders and how the user is meant to interact with the delivered services. To support this process, a list of requirements and a use case diagram are provided.


3.2 Requirements Elicitation
It is very important to grasp the scope of the system, what is the core functionality and what represents a ’nice to have’ feature. The elicitation step involves gathering clear and precise requirements, in order to model the system and its characteristics, a process that can be very complex in software development. Due to the fact that this project is mainly focused on research and less on providing a user-oriented tool, it only uses the main techniques for analyzing the system’s requirements


3.2.1 Functional and nonfunctional requirements 
When collecting and analyzing the requirements of a software, there are two aspects that need to be considered. The functional one refers to the features that the system needs to deliver, while the non-functional aspect takes into account constraints and how the system should behave.







Table 3.1 lists the requirements of the proposed solution.

                   
              
###    Functional Requirements

• The system should classify an image into one of 6 emotions.

•The system should include an automatic face detection algorithm.

• The system should allow for manual face extraction. 

• The system should include techniques
for extraction of meaningful
facial features.

• The system should deliver a trained classifier.

• The system should deliver a simple GUI.

• The system should allow the user to upload new images.

    
###  Non-Functional requirement:
  

• The system should be implemented in OpenCV.

• The system should produce graphs showing performance.

• The system’s GUI should be simple and clear. 
 Table 3.1: Functional and non-functional requirements




3.2.2 Purpose
The purpose of the project is to give a machine the ability to detect the sentiment of the user and perform an action based on it. The machine runs algorithms based on user’s facial features through a trained Neural Network model to detect the levels of every emotion shown by the user.
3.2.3. Documentation Conventions
The product uses a Sans-Serif for the display of the ‘name’ of the emotion detected in the output segment of the project.
3.2.4. Intended Audience and Reading Suggestions
The product can be applied to all groups and sections of people in the society. The model has been primarily trained for Age group ranging between 18 – 50, who come from different ethnic backgrounds such as Euro-Americans, Afro-Americans, and other groups.
3.2.5 Product Scope
The product is created for the sentiment analysis of human faces and to grasp the human emotions as an input for further analysis. The facial emotion state is one of the most visible features of a human being and detecting these emotions along with their levels can further help in the fields of automated Counseling, for conducting Emotional Therapy session and for automatic stress relief using Binaural Beats.

3.3 Overall Description
3.3.1 Product Perspective
The product is a follow-on of face-detection using the HAAR-CASCADE classifier to detect faces. After the face is detected, it is extracted and convoluted into the neural network model for prediction. During the prediction, the edge features are extracted and passed through the Deep Neural Net and using the ‘Softmax’ function, we can predict the probabilities of the primary emotion states.
3.3.2 Product Functions
format_image( image )
Takes an image of any size as input and detects faces in the image using the ‘haar-cascade classifier’.
Checks if the image contains colored pixels ( Blue-Green-Red color format ), then converts it into Gray-scale and then loads the image.
After detecting the faces, we extract the face with the maximum area (max_area_face).
The extracted face is ‘cubic’ interpolated ( sharpened ) for higher accuracy while testing.
Overlays the formated face on the on the complete gray-scale image and returns the image.




EMR( )
Builds the Convoluted Neural Net Model using the ‘Tensorflow’ library.
Iterating the previously trained mode at the end of the convolution.
Calls load_model( self ).
Predict( self, image)
Predicts the probabilities of the image for the different classes.
load_model( self, image)
Compiles the complete model, appending all the layers together.
Loads the complete neural network model for execution.

3.3.3 User Classes and Characteristics
Class EMR
build_network( self )
predict( self, image )
load_model( self )



3.3.4 Operating Environment
The program has been tested on Windows 7, Windows 9, Windows 10 and all Linux distros successfully, given that the required dependencies are met.
3.3.5 Design and Implementation Constraints
The program is limited to systems with GPU-accelerated support especially NVIDIA GPUs with CUDA installed in the systems. As the neural network is trained in a GPU environment, therefore for testing and evaluation, a GPU enabled system is recommended. 
GPUs or Graphic Processor Units run parallel instructions which enable the software to process at 40 fps and provide an output within the reasonable time.
GPUs below 4 GB memory shall run at 30 fps, without NVIDIA ( CUDA support ), it may fail to execute altogether.
The system needs minimum language barriers and effectively uses English to display the ‘emotion’, the use of emojis have been effectively used to emphasize the necessary output.
3.3.6 user Documentation
Computer Vision: Algorithms and Applications by Richard Szeliski. This book gives a much broader view of the entire field, explaining low-level vision (corner and edge detection etc.), feature matching, system building, optimization.
Tensorflow for Deep Learning by O’Reilly. Provides extensive challenging machine learning problems with Tensorflow, Google’s revolutionary new system for deep learning.
Official Python 3 Documentation: docs.python.org/3/ provides the necessary but detailed requirements for writing efficient python code and debugging.


3.3.7 Assumptions and Dependencies
The project assumes the system has python 3 installed with the following packages and their dependencies installed:
Tensorflow ( tflearn )
OpenCV ( computer-vision library written in C/C++ )
sys ( default python package for performing system tasks )
os ( package to run through file systems in the computer )

3.5 Other Non-functional Requirements
3.5.1 performance Requirements
The product has been successfully tested on an Intel i5 core processor 3rd Gen, Intel i7 core processor and with GPUs Nvidia GTS 450, Nvidia GTX 700 and Nvidia GTX 1000 graphics processor. Minimum hardware requirements include 8GB RAM or higher, Intel i5 core processor (any generation) or higher, Nvidia Graphics Processor Unit of 2GB or higher.
3.5.2 Safety Requirements
As the software requires a high RAM usage and intensive GPU use, it is recommended to run the software after termination of all the other background applications.
3.5.3 Security Requirements
As the product currently does not require a mandatory user login, therefore there are no Security concerns involving the software.
3.5.4 Software Quality Attributes
The neural network model has been trained on a foreign dataset of facial images and hence performs comparatively slightly with lesser accuracy for Indian dataset of facial images.
The input can take large frame sizes ( >3MB ) as input can process it. 
3.6 Other Requirements
For better results, the user should be present in a highly illuminated environment.
The program detects a single face at a time, i.e the face that covers the largest area in the image. If a single user face is present in the image, then the analysis and prediction of the emotion detected is faster.


Chapter 4
Design

4.1 Chapter overview
This chapter presents the FER system from a large-grain perspective, depicting the design processes and its constituent parts, which have all led to the current implementation of the system.

4.2 Design methodologies
Software design is one of the most important steps of software life-cycle, as it provides the processes for transitioning the user requirements into the system’s implementation. There are a series of methodologies that can be adopted, which highly depend on the type of project, team and available resources.


From the various approaches of this design principle, I have chosen to use evolutionary prototyping.  It implies creating prototypes that will emerge as building blocks for the final software; therefore, the system is re-evaluated and enhanced after each version to provide a more functionality or a more accurate performance.

4.3 Architecture design
The proposed FER system has been developed as a standalone application, with no communication with other services or applications. The most important component incorporates all the functionality, which is itself divided into 3 modules, while the second one is a simple Graphical User Interface that allows user access to the system’s features.






Dependencies

The external component consisting of a dataset of images is used for training a model to recognize facial emotions and testing its performance. This acts as a dependency for the system because if the data is scarce, has a bad quality or varies significantly, the system will be poorly trained, hence will achieve inaccurate results.

Some of the solution’s functionality is achieved through available libraries ( HAAR-CASCADE.xml ). This leads to another important dependency, created by the use of a face detection library, whose accuracy has an impact on the overall performance.

4.4 Interface design
The system’s GUI has the role of allowing the user to only view the available features, rather than providing an extensive and modern software front-end.

Being a secondary component, it has been built as a simple, yet user-friendly interface, which integrates all the major functionalities. Both the design and development of the GUI were performed in Python’s extensive IDE environment, known as "spyder".


Chapter 5
Implementation


5.1 Chapter overview

This chapter presents the process of developing the proposed Facial Expression Recognition System. It first introduces the tools that were used, followed by a detailed description of the implementation of the functionality and the interface. It concludes with a system walkthrough and a brief presentation of the prototypic stages.

5.2 Implementation tools

As the goal of the project was highly targeted towards research, the entire system was developed in Python3, a high-level language and in spyder’s extensive scientific environment. Its capabilities are enhanced by integrating it with OpenCV, a library of functions mainly aimed towards Computer Vision usage.

5.3 Dataset

5.3.1 Cohn-Kanade dataset
The system classifies images of people expressing one of the basic six emotions: disgust, anger, fear, happiness, sadness or surprise. The dataset used for training and testing the system was chosen out of the free and publicly available datasets on the web,  namely Cohn-Kanade AU-Coded Facial Expression Database.

It contains images of 210 people that are exhibiting both posed and spontaneous expressions, along with their corresponding metadata which specifies the validated labels. In terms of data diversity, the subjects include both females and males, aged from 18 to 50 years old, who come from different ethnic backgrounds such as Euro-Americans, Afro-Americans, and other groups

There are 327 images of posed emotions, which come from 123 participants, and they have been labeled into 7 validated categories: anger, contempt, disgust, fear, happiness, sadness and surprise.

5.3.2 Selected data for the project
As the project’s scope is limited to the six basic emotions (anger, disgust, fear, happiness, sadness and surprise), the dataset was reduced to contain only the images corresponding to the classes mentioned above, resulting in a total of 309 examples, used for training and testing the system.

Moreover, for ensuring consistency of format, all images have been transformed into 8-bit Grayscaled to 48x48 pixels dimension.
5.4 Description of methodology

	 	 	
The proposed solution for the Automatic Face Expression Recognition System is composed of a series of modules, with well-de ned properties and actions, that follow sequential processes. If we look at the system from a high grain perspective, its main attributes are identifying the face from a given image, mapping the face pixels into a higher representation and ultimately decide the emotion class.

5.4.1 Face detection

	 	 	
Detecting the region of interest represents an essential part of any recognition system. Ideally, this process has to be performed automatically and with a very low false positive rate. One of the most famous frameworks for object detection that is currently being used, is called Viola-Jones.


5.4.1.1 Viola-Jones algorithm

	 	 	
In, Viola and Jones proposed a new algorithm for object detection, widely used for face detection. Their novel approach attains better results compared to previous methodologies, achieving fast detection and a low false positive rate.

	 	 	
The first stage of the system consists of computing and extracting the so-called Haar-like features, which correspond to the rectangle patches illustrated in Figure 5.3a. These templates are applied on top of a 24x24 image of a face (as depicted in Figure 5.3b), under all scales and locations.
Fig 5.3a-The 5 type of haar templates                     Fig 5.3b-Method for applying the rectangle                                                                                                                        features




	 	 	
Because computing the feature values would be an expensive operation, a new concept called 'Integral Image', was introduced, which allowed for constant time computations. This median representation enabled a fast and easy way for obtaining the feature values.

	 	 	
Lastly, a cascade of classifiers was used, in which the rest classifiers are simple and used to discard non-faces, and the stronger classifiers were used for sub-windows that might be facing.

	 	 	
5.4.1.2  Detection of faces using Viola-Jones

Due to its efficiency and universality, I have chosen the Viola-Jones algorithm for this project, in order to detect and extract the faces. For this, I have used the OpenCV library (namely CascadeClassifier) integrated with openCV, which offers an implementation of the algorithm.

	 	 	For detecting frontal faces, I have used one of the provided trained Haar classic ers, called 'haarcascade frontal face alt.xml', which successfully extracted 306 faces out of the total 309 images of the dataset.

	 	 	To ensure that the extracted faces are positioned in the same location, I have used an additional classifier, from the same OpenCV library, called 'haarcascade MCS eyepair big.xml'. This detects the region of the eyes, which is then used to adjust the left and right margins of the face window, to ensure the equal distance between eyes and the sides of the face. In this way, unnecessary information (such as hair, ears, background) is discarded and the extracted faces will have normalized positions.

	 	 	
The rest two pictures of Figure 5.4 show the face and eyes regions returned by the Viola-Jones detectors, outlining the side areas with not essential elements, while the third image displays the area which is ultimately extracted.


Two examples of the regions detected for face and eyes.
	
(b) The red rectangles depict the original face and eyes areas


	 	 	
The extracted faces are then resized to a standard dimension of 120x100 pixels in 8-bit Grayscale and stored in a new face dataset, which is used in the next modules, for feature extraction and classification.


THEORY OF FACE DETECTION CLASSIFIERS

A computer program that decides whether an image is a positive image (face image) or negative image (non-face image) is called a classifier. A classifier is trained on hundreds of thousands of face and non-face images to learn how to classify a new image correctly. OpenCV provides us with two pre-trained and ready to be used for face detection classifier
Haar Cascade
LBP classifier
Both of these classifiers process images in gray scales, basically because we don't need color information to decide if a picture has a face or not. As these are pre-trained in OpenCV, their learned knowledge files also come bundled with OpenCV opencv/data/.
To run a classifier, we need to load the knowledge files first, as if it had no knowledge, just like a newly born baby (stupid babies).
Each file starts with the name of the classifier it belongs to. For example, a Haar cascade classifier starts off as haarcascade_frontalface_alt.xml.
These are the two types of classifiers we will be using to analyze Casper.
2.1  HAAR CLASSIFIER
The Haar-Classifier is a machine learning based approach, an algorithm created by Paul Viola and Michael Jones; which (as mentioned before) are trained from many many positive images (with faces) and negatives images (without faces).
It starts by extracting Haar features from each image as shown by the windows below:

Each window is placed on the picture to calculate a single feature. This feature is a single value obtained by subtracting the sum of pixels under the white part of the window from the sum of the pixels under the black part of the window.
 Now, all possible sizes of each window are placed in all possible locations of each image to calculate plenty of features.

For example, in above image, we are extracting two features. The first one focuses on the property that the region of the eyes is often darker than the area of the nose and cheeks. The second feature relies on the property that the eyes are darker than the bridge of the nose.
But among all these features calculated, most of them are irrelevant. For example, when used on the cheek, the windows become irrelevant because none of these areas are darker or lighter than other regions on the cheeks, all sectors here are the same.
So we promptly discard irrelevant features and keep only those relevant with a fancy technique called Adaboost. AdaBoost is a training process for face detection, which selects only those features known to improve the classification (face/non-face) accuracy of our classifier.
In the end, the algorithm considers the fact that generally: most of the region in an image is a non-face region. Considering this, it’s a better idea to have a simple method to check if a window is a non-face region, and if it's not, discard it right away and don’t process it again. So we can focus mostly on the area where a face is.
2.2 LBP CASCADE CLASSIFIER
As any other classifier, the Local Binary Patterns, or LBP in short, also needs to be trained on hundreds of images. LBP is a visual/texture descriptor, and thankfully, our faces are also composed of micro visual patterns.
So, LBP features are extracted to form a feature vector that classifies a face from a non-face.Each training image is divided into some blocks as shown in the picture below


For each block, LBP looks at 9 pixels (3×3 window) at a time, and with a particular interest in the pixel located in the center of the window.
Then, it compares the central pixel value with every neighbor's pixel value under the 3×3 window. For each neighbor pixel that is greater than or equal to the center pixel, it sets its value to 1, and for the others, it sets them to 0.After that, it reads the updated pixel values (which can be either 0 or 1) in a clockwise order and forms a binary number. Next, it converts the binary number into a decimal number, and that decimal number is the new value of the center pixel. We do this for every pixel in a block.Finally, it concatenates these block histograms to form a one feature vector for one image, which contains all the features we are interested. So, this is how we extract LBP features from a picture.

CODE USING OpenCV AND PYTHON FOR HAAR CASCADE
`import required libraries`
`#import OpenCV library`
`import cv2`
`#import matplotlib library`
`import matplotlib.pyplot as plt`
`#importing time library for speed comparisons of both classifiers`
`import time`
`%matplotlib inline`
When you load an image using OpenCV, it loads it into BGR color space by default. To show the colored image using matplotlib we have to convert it to RGB space. The following is a helper function to do exactly that:
`def convertToRGB(img): `
    `return cv2.cvtColor(img, cv2.COLOR_BGR2RGB)`
cv2.cvtColor is an OpenCV function to convert images to different color spaces. It takes as input an image to transform, and a color space code (like cv2.COLOR_BGR2RGB) and returns the processed image.
For this, we need to keep at arms reach this very handy function cv2.cvtColor (converting images to grayscale).
This step is necessary because many operations in OpenCV are done in grayscale for performance reasons.
To read/load our image and convert it to grayscale, I used OpenCV’s built in function cv2.imread(img_path) and passed our image path as the input parameter.
`#load test image`
`test1 = cv2.imread('data/test1.jpg')`
`#convert the test image to gray image as opencv face detector expects gray images `
`gray_img = cv2.cvtColor(test1, cv2.COLOR_BGR2GRAY)`
To display our image, I’ll use the plt.imshow(img, cmap) function of matplotlib.
`#if you have matplotlib installed then  `
`plt.imshow(gray_img, cmap='gray')  `
 
`# or display the gray image using OpenCV `
 `cv2.imshow('Test Image', gray_img) `
 `cv2.waitKey(0) `
 `cv2.destroyAllWindows()`


OpenCV provides us with a class cv2.CascadeClassifier which takes as input the training file of the (Haar/LBP) classifier we want to load and loads it for us
`#load cascade classifier training file for haarcascade`
`haar_face_cascade= cv2.CascadeClassifier('data/haarcascade_frontalface_alt.xml')`
function detectMultiScale, which detects exactly that. Next are some details of its options/arguments:
detectMultiScale(image, scaleFactor, minNeighbors): This is a general function to detect objects, in this case, it'll detect faces since we called in the face cascade. If it finds a face, it returns a list of positions of said face in the form “Rect(x,y,w,h).”, if not, then returns “None”.
Image: The first input is the grayscale image. So make sure the image is in grayscale.
scaleFactor: This function compensates a false perception in size that occurs when one face appears to be bigger than the other simply because it is closer to the camera.
minNeighbors: This is a detection algorithm that uses a moving window to detect objects, it does so by defining how many objects are found near the current one before it can declare the face found.
`faces = haar_face_cascade.detectMultiScale(gray_img, scaleFactor=1.1, minNeighbors=5);  `
`#print the number of faces found `
`print('Faces found: ', len(faces))`
Faces found:  1
Next, let's loop over the list of faces (rectangles) it returned and drew those rectangles using yet another built-in OpenCV rectangle function on our original colored image to see if it found the right faces:
`#go over list of faces and draw them as rectangles on original colored `
`img for (x, y, w, h) in faces:     `
         `cv2.rectangle(test1, (x, y), (x+w, y+h), (0, 255, 0), 2)`
`#convert image to RGB and show image `
`plt.imshow(convertToRGB(test1))`



2.3 COMPUTING PREDICTIVE PROBABILITIES
For the classification of the input image, we have used softmax activation function to calculate the predicted probabilities for every class of emotion.
 

2.3.1 SOFTMAX ACTIVATION FUNCTION
The Softmax classifier is a generalization of the binary form of Logistic Regression. Just like in hinge loss or squared hinge loss, our mapping function f is defined such that it takes an input set of data x and maps them to the output class labels via a simple (linear) dot product of the data x and weight matrix W.
	 	 	
Testing and evaluation of results

6.1 Chapter overview
	 	 	
This chapter presents a detailed analysis of the system from the perspective of its performance and robustness. It introduces the methods that were used to test the system and it then presents the obtained results. Finally, it presents an alternative classification method and o ers a comparison of the outcomes.

6.2	Evaluation methods
6.2.1 Cross-validation
6.2.1.1 Method description
Adopting a validation technique is not only essential for estimating the performance of the system but also to be able to compare different models or versions of the same model, by modifying its parameters. 
Moreover, one of the biggest problems that systems which use Machine Learning algorithms have, is getting a big enough dataset. 

Having such large dataset would ensure proper training of the agent and would allow using the other half of the examples for a robust performance evaluation.

To overcome this limitation, a widely used validation technique in Machine Learning, is cross-validation. This method relies on repetitive divisions of the dataset, into training and testing subsets, in order to avoid over-fitting and capture the prediction error that the model exhibits. 
These are various adaptations of this technique, with different schemes of partition; this project uses the so-called k-fold cross-validation.

With this method, the dataset is randomly split into K equal subsets, out of which K-1 subsets are used for the training phase, while the remaining fold is used for testing. 

This process in repeated K times, such that in every round of testing, a different subset is used for validation.



6.2.1.2 Analysis of results
The proposed system uses a 10-fold cross validation method for splitting the 306 examples, therefore it performs testing on approximately 30 examples each round. Following the validation phase, an average accuracy of 86% is achieved for the implemented model.

( The above graph shows the average accuracy and standard error bars for a round of testing using 10-fold cross-validation. )

6.2.2 Confusion Matrix
It is very important to analyze the model not only from its performance perspective, but also to investigate how it behaves for each individual classes. 
Does it predict perfectly for class A but always miss-classifies class C, or does it have a fair performance for all classes? 
A very common approach to detecting such issues is using a confusion matrix. 
This is a table-like representation of the predictions that the model outputs during testing, illustrating how the examples have been classified.

Chapter 7
	 	 	
Conclusions

7.1 Chapter Overview
This final chapter summaries the achievements of the project as well as the challenges that were faced during its development. It also provides an outline of the possible improvements and their applicability, concluding with final remarks.

7.2 Project achievements
The proposed solution delivers a recognizer system for facial expressions. 

The most important achievement consists in the integrated functionalities and the obtained results. The system includes an automatic face detection mechanism and implements feature extraction techniques, tailored for the current problem.

 A Convoluted Neural Network model is trained on examples of faces and extended to support multi-classification. This successfully expands the system with the capability of classifying all six emotions, ultimately achieving an accuracy of 86%.

The functionality can be easily accessed by the user through a simple, yet intuitive GUI, which provides the ability to turn on the camera functions of the system and automatically requesting a classification.

7.3 Concluding remarks and reflections
Finally, this report demonstrates the achievements of the project but also presents an assessment of the performance and reliability. 
Overall, the proposed solution has delivered a system capable of classifying the six basic universal emotions, with an average accuracy of 86%.
 It extensively makes use of Image Processing and Deep Learning techniques, to evaluate 30 or fewer frames per second video input and derive its suitable features, such that, presented with a new example, it would be able to recognize the expressed emotion.

Personally, this project had a significant contribution to improving my knowledge of Computer Vision, Deep Learning, and Machine Learning methodologies and for understanding the challenges and limitations of image interpretation. 

Moreover, it helped me in developing a systematic approach to building such a system, including planning, design, and documentation, within a restricted amount of time.

To conclude with, I believe that the current solution succeeded to meet the project’s requirements and its deliverables. 
Even though it has a series of limitations, it allows for further extensions, which would enable a more in-depth analysis and understanding of human behavior, through facial emotions.

### Bibliography

1. Paul Viola and MichaelJ. Jones. Robust real-time face detection. International Journal of Computer Vision, 57(2):137–154, 2004

2.Timo Ojala, Matti Pietik¨ainen, and David Harwood. A comparative study of texture measures with classification based on feature distributions. Pattern Recognition, 29(1):51–59, 1996.

3.P. Lucey, J.F. Cohn, T. Kanade, J. Saragih, Z. Ambadar, and I. Matthews. The extended Cohn-Kanade dataset (ck+): A complete dataset for action unit and emotion-specified expression. In Computer Vision and Pattern Recognition Workshops (CVPRW), 2010 IEEE Computer Society Conference on, pages 94–101, 2010.

4.Ying-Li Tian, Takeo Kanade, and Jeffrey Cohn. Facial expression analysis. In Handbook of Face Recognition, pages 247–275. Springer New York, 2005.

