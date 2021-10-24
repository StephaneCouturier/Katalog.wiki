## Summary
This page describes all the features of the **Create** screen and how to use them.<br/>
From this screen, the user can **create a catalog of files**.<br/>
It is done in 3 steps:
1. Select the Source path: the device or directory with the files to be included in the new catalog.
1. Select options to include or exclude some particular files.
1. Define the storage (optional) and the name (can be generated based on the folder path), and Create

<a href="https://sourceforge.net/p/katalogg/screenshot/Create_1.03.png"><img src="https://sourceforge.net/p/katalogg/screenshot/Create_1.03.png" alt="create screenshot" width="800"/></a>

## Select the Source path
The source path for the device or directory with the files to be included in the new catalog can be selected in 3 ways:
1. by typing the path in the text edit zone
1. by using the treeview of the file system, just expand and click on the right device or directory
1. or by click the button _Select_ which will open a dialog window to help selecting the folder.

The selected path will always appear in the text edit zone, and the application will use this path to browse and catalog its contents.

## Select options to include/exclude files
### include File Types:
The contents can be limited to a particular type of files, 4 are available and will include files with the extensions as listed here:
* Image: .png .jpg .gif .xcf .tif .bmp,.raw
* Audio: .mp3 .wav .ogg .aif
* Video: .wmv .avi .mp4 .mkv .flv .webm
* Text : .txt .pdf .odt .idx .html .rtf .doc .docx .epub

### Other options:
#### Hidden files
They are not included by default but it is possible to include them (this option will be remembered for the catalog).

#### Exclude folders: 
It is possible to exclude entire folders from being cataloged.<br/>
By clicking on the button "Edit list of folders to be excluded", the application opens (or propose to create) a file to enter as many folders to exclude as needed.<br/>
Each folder should be list in the first column, 1 per line.<br/>
Note: these exclusions are **global**, which means that these folders would be excluded for all catalogs.<br/>


## Define storage, name and Create
#### Storage device
It is possible to associate a Catalog to a Storage device, and facilitate later search or statistics.<br/>
It is not mandatory when creating a catalog, and can be updated later in the Catalogs screen.<br/>

#### Name
Enter a name for your catalog.<br/>
The button _Generate_ can create a name based on the folder path, replacing slashes per underscored.<br/>
<br/>
When ready, clicking the button Create catalog will start the process of browsing the path and will create a .idx file listing all contents.<br/>
Once the process is completed the Catalogs screen will be display to start using the new catalog.<br/>

## Development
The main developments for this screen may be:
* to customize file types
* exclude folders by catalog
* exclude folders by the name
* For more details, see [Backlog of Create development](https://github.com/users/StephaneCouturier/projects/1?card_filter_query=create).