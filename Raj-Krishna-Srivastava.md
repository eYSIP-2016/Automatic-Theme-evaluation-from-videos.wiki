### JUNE 30,2016
Repeated testing of the code taking videos from different angles and different lightening conditions. Changing the camera distance checking the effect on audio processing and stuff.

### JUNE 25,2016
1. Led detection with difference in ROI.
2. Position Detection of the Led Glow (picking and deposition.)
3.Mapping with the box numbers.

### JUNE 21,2016
1. Detection of numbers using OCR.
2. Led detection via hue values, rgb values.
3. Study other techniques to do the same.

### JUNE 17,2016
Trying to find equations of line from arena itself was very challenging sine some of the lines in arena were not visible due to reflections. Hence decided to extract path (black lines) from the input image and map it to homographed image.

### JUNE 14,2016
To save computational time thought that instead of generating trace file and comparing pixels within a confined window why not try and find the difference of two images- Present frame and standard image of arena. This way all the pixels except that of robot will be set to zero. Then comparing the mean of the robot with equation of lines could tell us the error. But instead of saving time it is taking more time and isn't much of use.

### JUNE 12,2016
Working on samples to show for presentation. Created Latex presentation.

### JUNE 11,2016
Working on path evaluation by different approach. Previously I manually drew lines. What if I provided equations of line, or tried to program it to identify the line, calculate its equation and then check if robot is following the the path or not.
 
### JUNE 10,2016
Took Sample runs to test logic of my code. Problem of stable camera. Tried using handycam with tripod stand but that camera is not wideangle and sticking webcam on the ceiling does the trick for small portion of arena.

### JUNE 09,2016
For the last 3 days have been trying to track the robot and generate trace file. I have predefined the path by drawing it on the image and am checking how much is the mean of the object deviating from the above marked path. On the verge of achieving first deliverable to see if a robot is following black/white line or not. 

### JUNE 06,2016
Implemented mean shift algorithm on my own to identify the robot and track it.Mean Shift Algorithm tracks objects on the basis of the feature of an object. Features can be intensity, color, gradient, etc. In the initial frame the object is chosen. Now the histogram is obtained and we come up with a PDF from this histogram. Histogram basically gives the frequency of each of the pixel value. In the next frame we obtain the PDF of the same region and if the object has moved the PDF will not be exactly same. Now we use the Bhattacharyya Coefficient to check the similarity between the two PDFs any try to maximize the Bhattacharya Coefficient .Here we use mean shift which iteratively shifts the center of our ROI toward increasing Bhattacharya Coefficient until it reaches the maximum value. 

### JUNE 04,2016
Still working on homography. Seeing concepts of GPU processing. But unable to perform  it due to lack of hardware.

### JUNE 03,2016
Tried and implemented homography using the previous code and some addition of my own. Automated the corner determining process without having to give it manually. 

### JUNE 02,2016
1. Tried different methods of thresholding and masking. Implemented it on different videos provided during competition and realized that a constant threshold value did not apply for all videos as they were shot in different lightening conditions and even a fixed threshold value did not yield results for videos in which lightening conditions changed during filming. 

2. Tried to improvise with HSV as well but failed.

### JUNE 01,2016
1.Understood provided code for homography.

2.Studied Mean Shift Algorithm.
### MAY 31,2016
1.Installed octave and studied basic functionality.
### MAY 30,2016
1.Installed matlab and studied basic functionality.