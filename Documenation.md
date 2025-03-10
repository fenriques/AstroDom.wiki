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

## Charts
Four plots for the selected images are presented in a new window.
Zoom and panning should allow to inspect the data better.
The red dotted line is the current threshold

