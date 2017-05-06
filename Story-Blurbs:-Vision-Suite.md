# Visual Suite Development

**4/18/17** - The intent of the visual suite is to provide multiple methods of locating and sizing a foam soccer ball with in a image taken by the Neato robot platform. In order to quantify and understand the accuracy of methods to be implemented in the visual suite, a simple script was created to both display the output of those methods against the input image as well as calculate the discrepancy between the methods' outputs and the actual location of the ball.

This script, [accuracyChecker.py](scripts/accuracyChecker.py), contains a class of the same name which requires the name of the image file to be tested against as well as the name of the file that contains the images label. The path to the directory containing these two files is assumed to be identical and is also passed in to the class when it is initialized. The label file, [locator_labels.yaml](images/locator_labels.yaml), contains the sizes and x,y-location of the soccer ball in each of the test images. The label takes the form of 

`##_neatoSoccer.png:`<br>
&nbsp;&nbsp;`location: [x,y]`<br> 
&nbsp;&nbsp;`size: int`

where ## is replaced with the image's sequence number, x and y are replaced by the x,y pixel location of the ball's center in the image, and int is replaced by the diameter of the ball within the image. These labels were created via trial and error until visually correct when drawn in circle form on the original test images. 

The accuracyChecker script passes the test image to each method in the visual suite and records the returns.  Static return placeholder code is currently in place in each of visual suite locater methods to confirm the accuracy code was functioning correctly. They return information in the form of *(x,y),size*, where x,y,size are all integers. The accuracy script then calculates the Pythagorean distance between the label's x,y-location and the visual suite method's x,y-location as well as the absolute error in size between the label's size and the visual suite method's size. In addition to calculating the accuracy of the visual suite's methods, they are also visualized using openCV's circle function. 

![documentation/accuracyChecker_labelled](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/accuracyChecker_labelled.png)

Here is shown the current call and output of the accuracyChecker.py script. In red is the label. The green and blue circles are the results of the visual suite methods. Note also the readout in the terminal of the quantitative accuracy of the two visual suite methods.  

**4/21/17** (posted 4/24/17) - The [first implementation](https://github.com/cebeery/extended_neato_soccer/blob/master/scripts/VisionSuite/colorFilteredCOM.py) of ball locating and sizing was completed.  This implementation was based calculations of size and image moments after on a simple color filter was applied to the image. A simple GUI for setting the color threshold boundaries was created and a setThreshold flag was added to the colorFilterCOM.py script to call the GUI. When run as main, the flag is set as true and the GUI allows for the boundary values to be changed whilst by default it uses preset boundary values. Like with the original neato_soccer assignment, a cursor callback is in place on the original image to read out the pixel color values for use with manual thresholding.  

![documentation/colorFilteredCOM_thresholding.png](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/colorFilteredCOM_thresholding.png)

As the foam ball being used for this project is a bright neon green, there was a clear color difference between the ball and the rest of the room. The final boundaries were chosen to minimize noise at the cost of having the full sphere. This was done to ensure there would be an accurate center of mass for the ball. 

After color filtering, the image moments of the resultant binary image were calculated. A description of what these moments are can be found on this [Wikepedia page](https://en.wikipedia.org/wiki/Image_moment). However the moments were calculated using OpenCV's cv2.moments function. From these, the x,y-coordinates of the centroid of the white pixel blob could be found. 

The size of the blob was determined by adding up its pixels as an estimate of area, then applying the area of a circle formula to extract the radius. Originally, the found radii were dramatically too small. This had two causes. First, the black pentagon patterns on the foam ball were being filtered out. Second, the edges of the ball were slightly eroded by the color filter. To address the first problem, an approximation of how much area was lost to the black pentagons was made using the ratio of surface area of pentagons to hexagons on a standard buckyball (a.k.a. an angular soccer ball). This worked out to be 0.4:1. The approximation did not take into account the roundness of the ball, the possible difference in projected verse surface area, nor the possible difference caused by viewing the pattern from different angles. These were considered beyond the scope of this first, simplest implementation of ball locating. The second issue, that of the color filter eating at the edges of the ball, was not addressed. The estimated circle after the addition of another 40% to the calculated area became acceptable. 

![documentation/colorFilteredCOM_accuracy.png](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/colorFilteredCOM_accuracy.png)

An example of the accuracy when tested using the accuracyChecker script is shown above. Red is the image's label. Green is the implementation’s guess. For most of the 7 test images, the distance error was 2-4 pixels. Similarly the sizing error was 4-5 pixels (radius).  However there were two exemptions. These are representative of the limitations of the ball locator method. First, occlusion due to the ball being partly off camera or behind objects causes both the number and spacial distribution of pixels to be different than that of a full sphere. Namely, the center of mass may be shifted from the sphere's center and the size of the sphere is noticeably smaller than it should be. 

![documentation/colorFilteredCOM_large.png](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/colorFilteredCOM_large.png)

Second, close images of the ball tend to have larger than calculated radii. This could come from two sources. It is possible that the color filter is cutting of a set ratio of the ball and due to the larger size, this results in more pixels lost. Alternatively, the error in pentagonal area ratio used (see notes in previous paragraph) could be more noticeably in a higher quality image of the ball. 

**4/22/17** (posted 4/25/17) - For the second implementation of ball locating, use of OpenCV's SimpleBlobDetector was attempted. However it proved to provide some difficulty. In the end, the method was unable to detect the soccer ball. Below is described the various attempts improve the parameters and to help the algorithm out via preprocessing the images.   

The first attempt used a simple grey scale conversion of the image. This found several points in the background a couple pixels wide as well as two of the black pentagons on the ball itself. The circles were larger than the circles found in the background but noticeably smaller than the pentagons themselves. In terms of value (aka the grey scale), the ball is similar to its surroundings. However in terms of hue and saturation, the ball becomes a blurry light blob. Running the SimpleBlobDetector on each of those images provided no improved results. The hue image, which has the visually most distinct representation of the ball returned not even blobs from the background. Worried that it was the blurriness of the image that kept the circle from being detected, various sharpening kernels were applied to both the hue and original grey scale image. This did not improve results. Finally the detector was used on a simplier image of various solid color circles on a white background. The detector found slightly less than half the circles. In addition, the radius of the circles were distinctly too small. 

In addition to changing the input image, different parameters were tested. By default, simpleBlobDetector looks for dark blobs, however a flag can be set to make the blob detector look for light colored blobs instead.  This resulted in finding new small background circles but not the ball itself within the original grey scale image. Filtering by size was also attempt on the range of 20-200 pixels radii. This was consistent with the labels of the seven neatoSoccer images. A range of 50-80 was also attempted on a subset of the images. Neither test resulted in any blobs being detected. minDistBetweenBlobs parameter was able to successfully tuned for the simple circle image to remove false circles. Varying it in the neatoSoccer images seemed to have no effect. 

Its possible that improved preprocessing to completely remove the background would allow for the soccer ball to be detect. For now however, the SimpleBlobDetector will be but aside and a different implementation will be attempted. first. 

**4/24/17** (posted 5/6/17) The third circle detection implementation examined was Hough Circles. Even before adjusting parameters it was clear this would be a more feasible implementation than the previous. Although it detected many false circles, the soccer ball was detected. 

![Untuned Hough circle result](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles_raw.png)

Like SimpleBlobDetector, the minimum and maximum size of the circles could be set in addition to the convergence threshold between detected circles' centers. Filtering by size was also attempt on the range of 20-250 pixels radii. This was consistent with the labels of the seven neatoSoccer test images. The Hough circles call also has two unlabelled parameters that as used for the internal contour finder. By default, the first is approximately twice value of the second. However, better results were found at a ratio of 1:1. In addition to changing parameters, image pre-processing was applied in the form of a blur. Below show a median blur of kernel size 5. The blue circle represents the circle the Hough circle function is most certain of. 

![Parameter Adjusted Hough circle result](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles_firstFilter.png)

Several different blurs were tested including averaging, median blur and Gaussian blur. Square kernel sizes of 3-13 were tested. A bilateral filter was also test. The kernel sizes needed to be substantially high before good results were seen. Sizes of 9 tended to find strictly the ball as the most certain circle or nothing. The median and Gaussian blur at kernel size 7 tended to cut out many of the false positives while still finding the soccer ball.  Some blurring attempts changed where the circle was seen or completely filtered out the soccer ball. 

![Final Blur Hough circle result](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles.png)

![Blur Misaligning Hough circle result](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles_blur.png)

Some other attempts at processing were made. Image masking based on saturation, hue, and color were attempt. Circles were no found in these attempts. Direct feeding of blurred hue and saturation image components was tested will some positive result. 

![Saturation Hough circle test](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles_saturation.png)

![Hue Hough circle test](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/houghCircles_hue.png)

The final set up used a median blur of kernel size 9 on a normal greyscale image. This had 2/3 positive results on the test images. If more time is spent on this implementation, the strictness of the solution set will be moderated to consistently find the ball, even if it is not the most certain circle. A second filter will then be applied to the circle set to remove false positives via an average color in circle check. 

**4/25/17** (posted 5/6/17) After having trying to pre-process the image with various blurring filters for the Hough circles implementation, additional effort was made to the SimpleBlobDetector implementation along the same lines.

![SimpleBlobDetector on simple background test image](https://github.com/cebeery/extended_neato_soccer/blob/master/documentation/blobDetector.png)

To get a more accurate representation of the soccer ball images, the simple test image was inverted. This allowed searching for light colored blobs instead of dark. With the application of a blur, most of the circles in the test image were found centered and to scale. However additional finicking of blurring and detector parameters were unable to improve detect of the soccer ball. 