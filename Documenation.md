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

