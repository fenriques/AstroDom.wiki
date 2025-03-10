# ASTRODOM Manual

![AstroDom Workflow](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/astrodom_worflow.png)

The first step after installing AstroDom is to create a new project.

## New Project 
The root container for data in AstroDom is a project, that is what identifies an imaging target. E.g. 'M 42', or 'Orion Nebula'.
In case of a multitarget project, for example a mosaic, the project name should be the whole target. E.g. 'M31 Mosaic'. The panels will be separated in the daschboard.

The 'base folder' is the the folder under which all the images in the project are saved. AstroDom will search in any subfolder.

The 'date' is used only for sorting projects.

'Status' is used as a filter for 'active'/'archived' projects. Only active projects are shown in the 'current project' selection for better readability. Pushing the 'Archive' button toggles the archive / active projects in the dashboard.

## Edit Project
When the base folder of an existing project is changed, any sync operation will be done on this new folder. Data in the database could be deleted but no files are removed from the file system

## Sync

AstroDom keeps its internal database and thus the dashboard, synced with the base folder of the project.
This is what happens pressing 'sync':
- If there are new files in the base folder, they will be parsed and added to the database and shown in the dashboard.
- If files are removed/ deleted from the base folder, they will be canceled from AstroDom database and dashboard.

Additionally, when the sync button is pressed, a confirmation of the syncing behavior is presented:
- YES will compute again the images data like FWHM, Eccentricity etc. Requires more time.
- NO files that are already in the database will be skipped. It saves time.

## Star Analysis
The goal of this tool is to find the correct parameters to detect the 'best' stars that are then used to calculate FWHM, eccentricity and SNR. 

Click on an image row in the dashboard and then press 'star analysis'. 
Press 'Analyze Image' and see what happens, click then on the single rows (stars) in the left table to see the shape of a star, the more gaussian the better of course. Something like this:
image.png


If many of the stars have bad shapes or too few stars are detected you can fine tune the parameters in the upper part of the window.
- Crop Factor and # Stars are there for performance reason, the higher the crop factor the fastest (low crop factor can even crash the system). # stars leave 30
- Image bit depth: 16bit. Should be always like this
- Binning according to your image.
Then the useful parameters:
- Lower the threshold if too few stars are detected. Too low and the stars will be too close to the noise level.
- Radius, increase it if the stars are cropped by the box size.
- Saturation (clipping) threshold. If the brightest stars shape is flat at the top, lower it.  I find that 95 is good for me.
## Charts
Four plots for the selected images are presented in a new window.
Zoom and panning should allow to inspect the data better.
The red dotted line is the current threshold

