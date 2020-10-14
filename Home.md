IMANNO (IMage ANNotation Toolkit) is a graphica image annotation software, developed by the Institut of Imaging & Computer Vision, RWTH Aachen University, Germany (https://www.lfb.rwth-aachen.de/en/).   
  
With IMMANO, _**contours**_, _**bounding boxes**_, _**ellipses**_, _**dots**_ and _**lines**_ could be made and labeled, serving as the training ground truth for learning based detection and segmentation algorithms. 

# Installation:
IMMANO is written in python. 


# Working mode

IMANNO saves annotations as _**.hdf5**_ files, one annotation file for each image. Details about 

You can use IMANNO in _**file mode**_ or _**project mode**_, which manage the annotations differently. 

The file mode will save the annotation file alongside the image file with the same name (different file extension). When opening an image, it also searches the annotation file in this way. While in the project mode annotations of all imported images will be managed centrally, saved under the subfolder _**/annotations/**_ of the project folder. 

The project mode will only be activated if a project file **_.improj_** is opened. To create/open a project, use: _**menu -> File -> New/Open Project**_. 


Open images:
* File mode: annotations will be saved alongside the image file with the same name
* Project mode: 

# Other topics
* export annotations as other formats
* [aaaa](https://github.com/looooongChen/IMANNO/wiki/annotation-file-(.hdf5)-structure)