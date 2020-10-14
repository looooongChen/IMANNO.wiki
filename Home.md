IMANNO (IMage ANNotation Toolkit) is a graphica image annotation software, developed by the Institut of Imaging & Computer Vision, RWTH Aachen University, Germany (https://www.lfb.rwth-aachen.de/en/).   
  
With IMMANO, _**contours**_, _**bounding boxes**_, _**ellipses**_, _**dots**_ and _**lines**_ could be made and labeled, serving as the training ground truth for learning based detection and segmentation algorithms. 

# Installation:
IMMANO is written in python. 


# Working mode

You can use IMANNO in _**file mode**_ or _**project mode**_. The file mode will process each image separately, while in the project mode annotations of all imported images will be managed centrally. The project mode will only be activated if a project file **_.improj_** is opened. To create/open a project, use: _**menu -> File -> New/Open Project**_. 

The annotation of each image will be saved as a separate .hdf5 file. In the file mode, the annotation file will be saved alongside the image file with the same name (different file extension).   

Open images:
* File mode: annotations will be saved alongside the image file with the same name
* Project mode: 

# Other topics
* export annotations as other formats
* annotation file (.hdf5) structure