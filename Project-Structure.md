This page contains information about the structure of a project that is stored by SantosGUI.

SantosGUI stores projects in the user's `Documents/SantosGUI/project_dir` folder. This is required to be hard coded and not relative to SantosGUI's path because the project location needs to be constant, even when SantosGUI is packaged and run from a temporary folder.

A "project" is a folder in that `project_dir` directory that contains all of the necessary files for SantosGUI to keep track of its projects. Inside of the folder, there are some files and folders.

### Files

##### `config.cfg`

This config file contains information about the project. Relevant information in this file includes:

- The name of the project
- The IP address of the SantosCloud server to use
- The email to be notified of completion of long-running processes
- The video to use
- Configuration parameters

##### `video`

The directory also contains a copy of the video to be analyzed.

### Folders

##### `homography`

The `homography` folder contains images and text files that store the user's homography configuration for the project.

##### `results`

The results directory will contain results from the analysis after analysis has been run. This includes:

- highlight.mp4: A video of the nearest misses analyzed
- santosreport.pdg: A safety report for your intersection

##### `feature_video`

The `feature_video` directory will store a copy of the video used to tune the feature configuration parameters.

##### `object_video`

The `object_video` directory will store a copy of the video used to tune the object configuration parameters.
