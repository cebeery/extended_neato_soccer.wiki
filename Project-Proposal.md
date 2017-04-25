# Neato Soccer Extended Project Proposal
Nick Francisci and Claire Beery  
Computational Robotics   
Olin College SP17

## Topic Space
The topic of this project is to extend the neato soccer activity from earlier in the term by attempting several methods to more rigorously identify the soccer ball and its traits in a 2D image.  Once/if the ball and its location have been identified, the robot should align itself with the ball and drive forward to “kick” it.  In this project we would like to identify if a ball is visible to the robot using machine learning and compare several methods of identifying the size and position of the ball.  

## MVP Implementation
The overarching code design will be a 4-state FSM ROS node class.

The first state, Determine Ball Existance, will be implemented with a trained neural network. The code for the network will be implemented as a library, and called by the ROS node.  This state will output a end node response if no ball is found. If a ball is found, the FSM will transition to the second state.

The second state, Locate the Ball, will have several implementations.  These implementations will be stored in individual scripts as libraries for the ROS node to call.  This state ends when the process of identifying the ball and its traits is complete and the relevant class attributes have been updated.  These attributes are at minimum x,y-position of ball center in current camera image.

This triggers a shift to the third state, Aligning with the Ball.  This state takes the attributes updated in the second state to determine at minimum the offset of the soccer ball compared to the center of the camera’s view.  This value will feed a proportional controller that sets the turning speed of the Neato with the goal of having the soccer ball directly in front of the Neato. If the ball is already within an appropriate threshold of the center of the camera, the fourth state is called. Elsewise, the FSM will loop back to the first state.

The fourth state, Kicking the Ball, simply drives the Neato forward.  For the MVP, this will be non-looping.  The fourth state will end when the forward bump sensor detects contact with the ball. 

Our first attempt at creating a neural network to detect the soccer ball will be to use SciKit-Learn’s multi-layered perceptron (MLP) classifier to learn a mapping from images with or without balls to a confidence from 0-1 that a ball is in the image. To gather these images, we may pre-train the network with online images and fine-tune it with a number of images taken in our classroom.

We will implement ball localizing with a variety of methods including blob detection and simple center of mass calculations after color filtering. If the neural network appears to be doing well with ball detection, we may extend it to also estimate ball position. Each implementation should output a circle center and circle size. These values need not be correct. Where these values are incorrect, the final report writeup should include what we think went wrong and what future steps we might have taken towards fixing or identified the issues. Example stills will be taken and hand labeled for the purpose of use in determining the accuracy of the different methods used.  An additional test script will be created to visualize the various using labeled still input image.  At minimum this visualization should include an overlay of the detected circle for each method as well as an overlay of the correct circle on the image.  The script should also output the difference between the method detected circles and the label as a printed statement. The individual libraries will handle visualization of the methods themselves.

## Risks 

The neural net is an all or nothing implementation. Could be worked around for testing by simply assuming there is a ball in each image (and putting a ball in front of the Neato).

The needed number of training images is unclear and could be hard to get enough images or of sufficient variety. Pretraining the model may help, but it is unclear if this will be useful or sufficient.

Shape detection could end up having unexpected hiccups in the creation.

## Possible Extensions

* Continuous Code  
    * One possible extension is to make the kick code continous by moving the ball position threshold into the second state and remove the bump sensor end condition.   
    * A second possible component of this is to add a state for the robot to look for the ball if not ball is seen, such as by rotating.   
    * An alternative to the looking for ball state is to have the first state loop until a ball is placed in view as opposed to triggering a end condition or rotating to find the ball.  
* Multiple Object Detection  
    * The neural net could be trained to identify not only if there is or is not a ball but also other objects such as goalies (Neatos) or the goal (Net? Trash Can? Tape?)  
* Add Another Ball Feature Detection Method  
    * Another implementation of shape detection could be attempted such as Hough Circles, RANSAC, Ramer-Douglas-Peucker, cv.SimpleBlobDetector  
    * The neural net could be trained to detect pose and size as well as existence  
    * Methods could be combined to improve accuracy such as adding bounding boxes or image filtering before shape detection   
    * Edge detection as a method of finding the ball’s location could be implemented  
    * Depth methods such as stereo image keypoints (with fitted hemisphere) or Markov Random Fields could be used to find the ball  
* Comparison of Tuning Parameters  
    * Most object identification methods have parameters that are tuned to the specific use case. For example, even small changes in color filtering thresholds could drastically affect where the center of mass of the object would be detected. Doing a comparison of the accuracy across variations of one or two of the parameters would be an insightful extension.   
* Distance Recognition   
    * A map of the distance to the ball given the size of the labeled circle could be determined and used as another method of stating detection accuracy.  
    * A map of the distance to the ball given the vertical location (and necessarily the horizontal location from the center of the camera for perspective correction) of the center of the circle could be determined and used as another method of stating detection accuracy.  
    * The neural net may be able to be used to detect the relative location of the ball as well as its existence.  
    * From either of these is a further extension to proportionally control the “kicking” speed. Lighter taps would result in better ball control for continuous looping.  However constant slow speeds could take a very long time to get to the ball if it is far away.  
* Edge Cases
    * Determine how to locate or identify the ball when it is very close, very far, obscured, or partially off frame. 
