# What makes up a Microscape Project?

**Every project in Microscape consists of 3 types of assets:**
1. A thumbnail image (.png) - To be shown on the project tile.
2. A JSON file (.json) - To be used to store important metadata.
3. A resources folder - To be used to store the images used for visualizations.

Let's discuss each one of these in detail.

## Thumbnail Image (.png)

* The thumbnail image is a single .png file that is used to show a small image on the project tile.
* This file is automatically created (a snapshot is taken) when a new project is created.
* The parent folder for this file is called "VolumeRenderingImages".
* Other than being shown on the project tile, it has no other role.

## JSON file (.json)

* The JSON file is a very important file that stores metadata related to the project.
* It is created when the user uses the create project form to create a project.
* Some fields of the JSON are populated directly from the form.
* Other fields like paths are populated using data returned by lambda functions.
* Let's look at an e.g. to understand the different fields in the file (including required fields)
  
![Example JSON file for a project](images/example_json.PNG)

1. `fileRealName` (required): This is the name that the user enters in the _"Name Project"_ field in the _"New Project"_ form. It is a misnomer as it actually means _"Project Name"_ and not _"File Real Name"_.
2. `fileName` (required): This is the unique project id that is fetched from a Lambda function call on AWS. It is also a misnomer as it actually means _"Project ID"_ and not _"File Name"_. 
3. `filePath` (required): This is the folder path to the resources folder of this project. Refer to the ["Resources Folder"](#resources-folder) section of this page for more details. This is also a misnomer as it actually means _"Folder Path"_ and not _"File Path"_.
4. `savePath` (optional): It has no purpose for the time being.
5. `fileType` (required): This is automatically when a folder is selected using the _"Locate Folder"_ section in the _"New Project"_ form.
6. `type` (required): I don't know what this is but it seems to be required for rendering. Automatically determined after folder selection.
7. `numChannels` (required): I don't know what this is but it seems to be required for rendering. Automatically determined after folder selection.
8. `numSlices` (required): The number of image files present in the folder selected. Automatically determined after folder selection.
9. `numFrames` (required): I don't know what this is but it seems to be required for rendering. Automatically determined after folder selection.
10. `notes`: It has no purpose for the time being.

* These misnomers were avoidable, but since some of the fields were hardcoded I did not want to mess up the code.
* I hence decided to go ahead with the existing ones.

## Resources Folder

* This is the main content of the project.
* It is the folder that contains all the images used to visualize (a.k.a. render) the project in Microscape.
* By rendering I mean launching/opening the project in Microscape.

## Important Notes

* Every project has a tile which is shown in the Microscape home screen. e.g.

![Example public project tile](images/example_public_project_tile.PNG)

* We only need the thumbnail image and json file associated with a project to create this tile. The resources folder is not needed for the tile itself.
  * The thumbnail image for the project is displayed on this tile.
  * The `fileRealName` field from the project json is used as the name on the tile.
  * The `fileName` field from the project json is displayed as the project id (PID) of the tile e.g. "PID: 4823".
* In order to open the project, we need the json file and the resources folder associated with the project.
  * The **filePath** field in the json file contains the correct local path to the resources folder which is used to open the project. More on this later.