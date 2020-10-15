IMANNO (IMage ANNotation Toolkit) is a graphica image annotation software, developed by the Institut of Imaging & Computer Vision, RWTH Aachen University, Germany (https://www.lfb.rwth-aachen.de/en/).   
  
With IMMANO, _**contours**_, _**bounding boxes**_, _**ellipses**_, _**dots**_ and _**lines**_ could be made and labeled, serving as the training ground truth for learning based detection and segmentation algorithms. 

# Installation
IMMANO is written in python. You can setup your open python environment and run the `main.py` to start the main GUI.  

## dependency:
* python = 3.x
* opencv = 3.x/4.x
* pyqt = 5.x
* h5py
* scikit-image

We recommend using [anaconda](https://www.anaconda.com/) to setup the enironment. You can use the env.yml file from the code repository to setup a conda environment conveniently:   

`conda env create -f env.yml`

## directly runable package:
If you are windows user, you can also download the directly runable package form the [release page](https://github.com/looooongChen/IMANNO/releases/tag/imanno_win64). The package actually contains the IMANNO code and a portable python distribution [winPython](https://github.com/winpython/winpython) with required packages installed. 

# Working Mode

IMANNO saves annotations as _**.hdf5**_ files, one annotation file for each image. Details to [Structure of the Annotation File](https://github.com/looooongChen/IMANNO/wiki/Annotation-File-(.hdf5)-Structure)

You can use IMANNO in _**file mode**_ or _**project mode**_, which manage the annotations differently. Current working modes is displayed at the GUI bottem left corner.

The "file mode" will save the annotation file alongside the image file with the same name (different file extension). When opening an image, it also searches the annotation file in this way. While in the "project mode" annotations of all imported images will be managed centrally, saved under the subfolder _**/annotations/**_ of the project folder. 

## open images in the "file mode":
IMANNO lists image items in the _**file list area**_ on the left side of the GUI. Double click of a certain item will open the image and load corresponding annotations (if exsiting). You can select images through the following two options: 
  
_**menu -> File -> Open File:**_ selected images will be displayed in the file list area, if a sinlge file is selected, it will be opened automatically  
_**menu -> File -> Open Directory:**_ all images in the selected directory (including subdirectories) will be displayed in the file list area 

Worth mentioning again, in the "file mode", annotations will be saved and loaded in the same folder as the image file.

## open images in the "project mode":

The "project mode" will only be activated if a project file **_.improj_** is opened. To create/open a project, use: _**menu -> File -> New/Open Project**_. 

After a project is opened, you can use the same options as in the "file mode" to selecte images. But selected images will be imported to the project and saved. Next time you open the project, the imported images will be automatically listed.

The right click menu is also activated in the "project mode" in the file list area. A few commands are available here:  
* _**New folder:**_ create a folder, which helps to better organize large image sets
* _**Rename:**_ rename a folder
* _**Import:**_ shortcut of "menu -> File -> Open Directory"
* _**Delete:**_ remove an image or folder
* _**Search:**_ search missing images, details to [Changed Image Locations](https://github.com/looooongChen/IMANNO/wiki/Changed-Image-Locations)

If a folder is selected, images will be imported into that folder, otherwise, into the top level hierarchy. Currently, nested folders are not supported.  

# Make Annotations

# Other topics
* [Export Annotations as Other Formats](https://github.com/looooongChen/IMANNO/wiki/Export-Annotations-as-Other-Formats)
* [Annotation File (.hdf5) Structure](https://github.com/looooongChen/IMANNO/wiki/Annotation-File-(.hdf5)-Structure)
* [Changed Image Locations](https://github.com/looooongChen/IMANNO/wiki/Changed-Image-Locations)
* [Shortcuts](https://github.com/looooongChen/IMANNO/wiki/Shortcuts)