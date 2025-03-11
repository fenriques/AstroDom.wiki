
AstroDom is a culling tool for deep sky imaging sessions and an archive for cataloging images.  
In a standard imaging workflow, Astrodom helps finding the best frames for image processing and stores the information about a target that can be retrieved at any time.

![Astrodom Workflow](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/astrodomWF.png)

During the whole life cycle of a project, AstroDom supports with these features:

![AstroDom Workflow](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/astrodom_worflow.png)

Refer to the above image for features that are described below, while the image below shows the sections in the main window:

![AstroDom Workflow](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/main_window.png)

## New Project 
The first step after installing AstroDom is to create a new project.

The root level for data in AstroDom is a project, that is what identifies an imaging target. E.g. 'M 42', or 'Orion Nebula'.
In case of a multitarget project, for example a mosaic, the project name should be the whole target. E.g. 'M31 Mosaic'. The panels will be separated in the dashboard.

The 'base folder' is the the folder under which all the images in the project are saved. AstroDom will search in any subfolder.

The 'date' is used only for sorting projects.

'Status' is used as a filter for 'active'/'archived' projects. Only active projects are shown in the 'current project' selection for better readability. Pushing the 'Archive' button toggles the archive / active projects in the dashboard.

![AstroDom Projects](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/projects.png)


## Edit Project
When the base folder of an existing project is changed, any sync operation will be done on this new folder. Data in the database could be deleted but no files are removed from the file system.

When a project is deleted by the user, the records from the database will be cancelled but no file on the filesystem will be deleted.

## Sync

AstroDom keeps its internal database and thus the dashboard, synced with the base folder of the project.
This is what happens pressing 'sync':
- If there are new files in the base folder, they will be parsed and added to the database and shown in the dashboard.
- If files are removed/ deleted from the base folder, they will be canceled from AstroDom database and dashboard.

![AstroDom Sync](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/sync_confirmation.png)

Additionally, when the sync button is pressed, a confirmation of the syncing behavior is presented:
- YES will compute again the images data like FWHM, Eccentricity etc. Requires more time.
- NO files that are already in the database will be skipped. It saves time.

## Star Analysis
If the sync process fails in finding reliable values for FWHM, Eccentricity and SNR, this tool could help finding the best configuration of the fitting algorithm.

In comparison with PI, AstroDom parses a much smaller set of stars while focusing more on the quality of sources.

The star detection algorithm looks for stars in an image using the DAOFIND ([Stetson 1987](https://ui.adsabs.harvard.edu/abs/1987PASP...99..191S/abstract)) algorithm and fits the PSF of a number of sources in the image.

These are the features of the analysis:
* Roundness: object roundness based on marginal Gaussian fits, measures the ratio of the difference in the height of the best fitting Gaussian function in x minus the best fitting Gaussian function in y, divided by the average of the best fitting Gaussian functions in x and y. A circular source will have a zero roundness. A source extended in x or y will have a negative or positive roundness, respectively.

* SNR: is the background signal to noise ratio.

* FWHM:The source(s) are fit using the [fit_2dgaussian()](https://photutils.readthedocs.io/en/2.0.2/api/photutils.psf.fit_2dgaussian.html#photutils.psf.fit_2dgaussian) function, which uses a [CircularGaussian PRF](https://photutils.readthedocs.io/en/2.0.2/api/photutils.psf.CircularGaussianPRF.html#photutils.psf.CircularGaussianPRF)  model with the [PSFPhotometry](https://photutils.readthedocs.io/en/2.0.2/api/photutils.psf.PSFPhotometry.html#photutils.psf.PSFPhotometry) class. 
The initial guess for the flux is the sum of the pixel values within the fitting region.
The absolute values could differ from Pixinsight but the relative behavior among sources is the same:

![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/PIvsAD.png)

Click on an image row in the dashboard, press 'star analysis' and the star analysis widget will open in a new window.

Press 'Analyze Image', wait for about 10s  and see the results in the table; clicking on table rows a view of the star profile is plotted on the right panel. Check the shape of a star, the more gaussian the better of course.

![AstroDom Star Analysis](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/star_analysis.png)

If most of the stars have bad shapes or too few stars are detected,  the parameters in the upper part of the window can help fine tuning the fitting algorithm.
- Crop Factor and # Stars are there for performance reason, the higher the crop factor the fastest (low crop factor can even crash the system). Leave the default values, change only after fine tuning the other params.
- Image bit depth: 16bit. Should be always like this even if the camera is not 16bit.
- Bin according to your image.

![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/selected_star_zoom.png)
![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/star_profile.png)


Then the useful parameters:
- Lower the threshold if few stars are detected, but too low values will allow stars that are too close to the noise floor.
- Radius, increase it if the star profile is cropped by the box edges.
- Saturation (clipping) threshold. If the brightest stars shape is flat at the top, lower it. 

## Charts
Four plots for the selected images are presented in a new window.

Zoom and panning should allow to inspect the data better.

The red dotted line is the current threshold.

![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/charts.png)

## Image Preview / Blink and FITS Keywords

When a row is clicked (not just selected), the right panel shows a preview of the image and a list of fits keywords.
The controls allow to zoom in and pan the image. 

## Rejection Threshold

In the controls section, there are four edit boxes: FWHM, Eccentricity, SNR and Alt.
These values are used as selection criteria for image rejections, when the 'Apply' button is pressed the dashboard is updated according to these limits.

![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/thresholds.png)

A mark is appended at the beginning of the row that matches the rejection limits. Even if only one parameter is below the threshold, the image is marked as (to be) rejected (OR operator).

## File operations

The goal of this widget is to remove (move or delete) files that are not worth processing.
If at least one image is selected in the previous step, the corresponding file can be moved to a new directory or deleted.

![Star Profile](https://github.com/fenriques/AstroDom/blob/master/astrodom/rsc/docs/file_operations.png)

**File are deleted from the database AND from the filesystem without any backup**

## Archive

When a project is completed and the image published, it could be a good idea to zip the files to save space on disk.
AstroDom archive allows to 'detach' the image files from the records in the database. Some feature will not be available anymore (sync, preview, star analysis, file operations) because the files are in another structure (zip file) but the data in the dashboard are still available.

From 'edit projects' change the project status to 'Archived' then the 'Archive' button toggle between active and archived projects.

