### JUNE 18,2016
### JUNE 17,2016
### JUNE 16,2016
### JUNE 15,2016
### JUNE 14,2016
### JUNE 13,2016
### JUNE 12,2016
### JUNE 11,2016
### JUNE 10,2016
### JUNE 09,2016
### JUNE 08,2016
### JUNE 07,2016
### JUNE 05,2016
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