The following settings can be made
* Experiment Name
* Background Colour
* Default Session Code
* Pen Colour
* Line Thickness (Pen)
* Pen Tiltline
* Gaussian Blob
* Pen Position Validation

### Experiment Name
The Experiment name is written to the results file. You can change it in the file "constants.py".  
Path: OpenHandWrite\getwrite\experiments\ExpTemplate\constants.py  
line 26: `EXP_NAME =  u'OpenHW Template'`
### Background Colour
The default background colour for the screen is light grey (200,200,200). You can change it in the file "constants.py". The color value is given in RGB (colours are represented by a triplet of values that specify the red green and blue intensities ranging from 0:255).  
NB: Some of the stimulus texts are displayed in white, so you won't see them if you change the background colour to white (255,255,255).  
Path: OpenHandWrite\getwrite\experiments\ExpTemplate\constants.py  
Line 34: `DEFAULT_SCREEN_COLOR = [200,200,200]`
### Default Session Code
The Default Session Code is set to "s1234". The session code will be displayed in a pop-up window after starting the experiment (and you can add for example a particpant number) and will be the name of the results file (e.g. "s1234.hdf5").


### Pen Colour


### Line Thickness (Pen)


### Pen Tiltline


### Gaussian Blob


### Pen Position Validation




