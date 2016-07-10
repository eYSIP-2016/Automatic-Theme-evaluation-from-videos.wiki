### JULY 02,2016
Testing of code in different conditions along with different video types and stuff.
### JUNE 27,2016
Written a C Code to evaluate the log files generated from Matlab Code, taking into consideration different conditions like what if buzzer does not beep if led goes on and off, or what if end is not signalled by 5 sec buzzer, or what if robot does not follow the line(how much is the error) and different stuff.

### JUNE 23,2016
Studied different types of filter like butterworth filter,chebyshev filter with their differences and uses. Applied various filters on the input signal to filter out all sound except buzzer beeps. This is indicated in the module ampli.m

### JUNE 18,2016
Started working on audio processing. Seperating audio from video files is bit of task. But audioread function reads it audio directly without having to seperate them. Moreover learnt about basics of audio processing, Time and frequency domain and their conversion procedure.
  
### JUNE 15,2016
Worked on OpenCV and python. It has inbuilt functions for mean shift and homography. It is much easier to implement and work upon.

### JUNE 12,2016
Made Progress presentation.

### JUNE 11,2016
Took sample runs to test code of corner detection from different angles. It is working fine with videos taken from above but in case the viewing angle is too low, there are problems. Sometimes markers are not visible. Sometimes some other pixels outside the arena is identified as marker. Need more robust method.

### JUNE 09,2016
Problems persisted with RGB color space that were used by my partner for thresholding so I tried using Euclaedian LAB color space.This showed the degree of variation from red to yellow and yellow to green. So thresholding just white was difficult. But identifying the red markers were awesome.

### JUNE 08,2016
Tried experimenting with OpenCV and python as code on Matlab was running slow. Online community suggested switching to OpenCV was good idea. Spent the day seeing basics of python and OpenCV.

### JUNE 07,2016
Still working on concepts of homography and mean shift.

### JUNE 06,2016
After having tried all different methods for corner detection, came up with the idea of putting markers and identifying those markers(via thresholding). 
Moreover am understanding the basic logic behind homography as well as mean shift. The references of the source are as follows:

[Research paper on mean shift](http://comaniciu.net/Papers/MsTracking.pdf)

[Homography PDF](https://drive.google.com/folderview?id=0B9xohWbebMN3RkZpWThYdHlvVXM&usp=sharing_eid&ts=574fd4a0)

[UCF Computer Vision Video Lectures](https://www.youtube.com/watch?v=M8B3RZVqgOo)

### JUNE 04,2016
Tried out different approaches to corner detection as specified on this [link.](http://stackoverflow.com/questions/1711916/find-the-corners-of-a-polygon-represented-by-a-region-mask)

### JUNE 03,2016
With harris corner detection first of the problem is that we do not obtain exact four corners as it uses variation in the gradient in the image. More about this method can be found in the following links.

[Logic of Harris Corner ](http://docs.opencv.org/2.4/doc/tutorials/features2d/trackingmotion/harris_detector/harris_detector.html)

[Mathworks functions](http://in.mathworks.com/help/vision/ref/detectharrisfeatures.html)

Then we resorted to some different techniques which we found on the following link
[Different approach for corner detection](http://stackoverflow.com/questions/1711916/find-the-corners-of-a-polygon-represented-by-a-region-mask)

### JUNE 02,2016
1.Next issue was that after thresholding the image the exterior was not smooth no matter how much erosion and dilation I did. Hence we needed some technique to find out coordinates of four corners of arena. So I tried using harris corner detection.
### JUNE 01,2016
1.Studied different types of images and different colour spaces used in representing them. Identified that regularly used color spaces were RGB,HSV, Lab(Gaussian) i.e Additive and so on. Knowledge of this was required in order to isolate the arena in the image which was white in color.
2.Tried to threshold the image using HSV color space and it did not yield required result as it would yield for different colours since white does not have a specific hue or saturation value. 

### MAY 31,2016
1.3.Learnt basics of matlab and octave.
### MAY 30,2016
1.Installed matlab.
2.Installed octave.
3.Learnt basics.