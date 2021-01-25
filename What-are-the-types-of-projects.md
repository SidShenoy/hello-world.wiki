# What are the types of projects?

There are only 2 kinds of projects in Microscape:
1. Public Projects: Accessible by anyone.
2. Private Projects: Only accessible by permitted users.

Let's discuss each one of these in detail.

## States for a project

Before we discuss further, it is important to understand that projects can be in one of three states:

<table>
    <thead>
        <tr>
            <th colspan=2 rowspan=2>States</th>
            <th colspan=2>Download Status <br> (boundary color)</th>
        </tr>
        <tr>
            <th colspan=1>Yes <br> (green)</th>
            <th colspan=1>No <br> (red)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th rowspan=2>Upload Status <br> (cloud icon color)</th>
            <th>Yes <br> (green)</th>
            <td align="center">Indicates that project is present on the cloud and also present locally. <br> (State 1)</td>
            <td align="center">Indicates that project is present on the cloud but not present locally. <br> (State 2)</td>
        </tr>
        <tr>
            <th>No <br> (red)</th>
            <td align="center">Indicates that project is present locally but not on the cloud. <br> (State 3)</td>
            <td align="center">Not possible.</td>
        </tr>
    </tbody>
</table>

* There is also a unique state for public projects in which the tile has a green boundary and no upload icon. This is like **State 1** but without the upload icon. So let's call this **State 4**.

## Public Projects

Public projects have tiles with a green boundary and no upload icon. e.g.

![Example public project tile](images/example_public_project_tile.PNG)

* Any user who has successfully logged in can access these projects.
* These projects are example projects that are shipped with Microscape.
* Consider the .json file for this project. Remember the `fileRealName` and `fileName` fields of this json.
* The paths to the 3 categories of files for such projects (as discussed here), are:
  * **Thumbnail Image**: Local path is `Assets/StreamingAssets/VolumeRenderingImages/<fileName>.png`.
    * e.g. `Assets/StreamingAssets/VolumeRenderingImages/4823.png`.
  * **JSON file**: Local path is `Assets/StreamingAssets/VolumeRenderingJsons/<fileName>.json`.
    * e.g. `Assets/StreamingAssets/VolumeRenderingJsons/4823.json`.
  * **Resources Folder**: Local path is `Assets/StreamingAssets/VolumeRenderingResources/<fileName>/`.
    * e.g. `Assets/StreamingAssets/VolumeRenderingResources/4823`.
* Since all public projects have all their assets stored in local paths with the `Assets/StreamingAssets/` prefix, Microscape lists the image names in the `Assets/StreamingAssets/VolumeRenderingImages` folder and creates a project tile for each project having both its .json and thumbnail image present locally. Remember that these are the only 2 files required to create the tile for a project.

### What are the states in which a public project can be present?

A public project can only be present in **State 4**.

## Private Projects

Public projects have tiles with an upload icon. e.g.

![Example private project tile](images/example_private_project_green_boundary_green_upload.PNG)





