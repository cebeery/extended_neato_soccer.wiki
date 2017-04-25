# Timeline

**FRI 04/07/2017** Team/Project Formation

**SUN 04/09/2017** Project proposal is due at noon 

**TUE 04/11/2017** Yoga Phase 1 due  
Milestones:     Overarching Code Frame; Minimum Number of Ball Images

**FRI 04/14/2017**    
Milestones:     Proportional Control and Kicking; Ball Location Visualization Script; Neural Net Library Running

**TUE 04/18/2017** Project Story 1 Due  
Milestones:     Color Filtering Framework and Ball COM; Ball Tinder

**FRI 04/21/2017** In-Class Design Review  
Milestones:    Minimum Number of Training Images; Updated Ball Locations Label File; Color Filtering Circle Sizing; Finish Neural Net Training Set

**TUE 04/25/2017** Project Story 2 Due  
Milestones:  Shape Detection Framework; Finish Neural Net

**Final Event**  
5/5/2017@9am  
Final Project Presentations and Demonstration  
Milestones:     Shape Detection Implemented 

# Milestones
## Overarching Code Frame 
This milestone requires that the master ROS node is in place with proper transitions between states in places and requirements of each module it will call documented.  Filler code that allows the node to pass between states with default information should be implemented until the modules are complete. 

## Minimum Number of Ball Images
A minimum of 5 images of the soccer ball we will be using will be captured from the Neato at various distances and positions within the view of the Neato.  Image labelling will be collected in a separate file in the form of a dictionary {“00_neatoSoccer.png” : [(x,y), size]}. This images will overlap with those used for the neural net. 

## Proportional Control and Kicking
States 3 and 4 will be implemented in the ROS node. These states will be heavily drawn from the original Neato Soccer project with the addition of a bump sensor to stop the Neato.  The outputs of stage 1 and 2 may stay manufactured via filler code for testing the functionality of stages 3 and 4. 

## Ball Location Visualization Script 
Visualizer for ball location data implemented. Must take in and correctly use still test images and labelling. An additional test script will be created to visualize the various using labeled still input image. Overlay circles and center points from the label should be visually correct.  Single method and multi-method detected circle modes should be supported.  Arbitrary data for the determined circle data can be used to verify functionality.  The correctness of the detected circle vs label should print to the command line for each detection method call.  

## Neural Net Library Running
SciKit Learn MLP running and able to produce some confidence value from an image, even if wildly incorrect.

## Color Filtering Framework and Ball COM
The framework for the color filtering implementation of ball detection has been implemented in a separate module. A color filtering of an image has been approximately tuned and a center of mass of the resulting blob is output. The size output returns can  an arbitrary value. Visualization of the filtered image is in place. This code will draw heavily from the original Neato Soccer project

## Ball Tinder
In order to obtain enough data for the neural net to work, we need a way to quickly classify a large amount of images. To do this, we will write a rosnode that streams video from the neato and spits out images for classification in a manner in which they can be rapidly, manually classified, such as using a right-left arrow key prompt for each image to classify as ‘ball’ or ‘not-ball’ respectively (similar to Tinder).

## Color Filtering Circle Sizing
The color filter implementation of ball locating is complete including circle size determination. Implementation can be called in main ROS node.

## Minimum Number of Training Images
As the number of images needed for training a neural net is nontrivial,  the process of collecting training images will be ongoing. By the time this milestone is reached, a minimum number of *** labeled images will be added to the image training library.  These images will include approximately the same number of images with and without a ball, over a range of distances and positions within the view of the Neato.  Image labeling will be collected in a separate file in the form of a dictionary {“00_neatoSoccer.png” : True}.  After this milestone, images will continue to be collected. Each class or time working with the Neato, 5-10 more images will be labeled and added to the image library. By separating this into multiple days, we can work on other aspects of the project in parallel as well as get a more diverse range of images. 

## Updated Ball Locations Label File 
As more images are added to the image library for the neural net, labels for images containing a ball will determined and added to the ball location labelling file (as described in Minimum Number of Ball Images Milestone)

## Finish Neural Net Training Set
With pre-training complete and ample training images gathered, we aim to finish gathering all of our training data for the network by this date.

## Shape Detection Framework
The framework for the color filtering implementation of ball detection has been implemented in a separate module. Output values can be arbitrary. Visualizations in place even if currently being passed unprocessed images or arbitrary values. 

## Shape Detection Implemented
Shape detection implementation is complete. Module outputs center of circle and circle size. Implementation can be called in main ROS node. 

## Finish Neural Net
By this date, the neural net able to look at images or video stream and determine whether a ball is present and, ideally, it’s location in the image.
