## Summary
* This page describes all the features of the _Catalogs_ screen and how to use them.
* The _Catalogs_ screen lists all catalogs of the [current Collection folder](https://github.com/StephaneCouturier/Katalog/wiki/Explore), each catalog is an index of files from a given location called "Source path".
* The row of buttons is enabled once a catalog is selected, allowing actions on the selected catalog.

<a href="https://a.fsdn.com/con/app/proj/katalogg/screenshots/Catalogs_1.08.png"><img src="https://a.fsdn.com/con/app/proj/katalogg/screenshots/Catalogs_1.08.png" alt="collection screenshot" width="800"/></a>

## Actions buttons
The buttons (act on selected catalog)
* **Search**:   Selects the catalog as a filter, and goes to the [Search](https://github.com/StephaneCouturier/Katalog/wiki/Search) screen, to quickly search files in that specific catalog.
* **Explore**:  Opens the selected catalog file in the [Explore](https://github.com/StephaneCouturier/Katalog/wiki/Explore) screen to view the catalog's files.
* **Rename**:   Renames the selected catalog file. (Warning: the catalog name will not be renamed in the statistics file. It can be done manually editing the statistics.csv)
* **Update**:   Updates the catalog by listing all files from its source path, according to its criteria (type of file, hidden files, tec.)
* **[Edit](https://github.com/StephaneCouturier/Katalog/wiki/Catalogs#edit)**:     Opens the file in your default text editor. See details below before modifying any field.
* **View**:     Shows the statistics of the selected catalog in the [Statistics](https://github.com/StephaneCouturier/Katalog/wiki/Statistics) screen.
* **Delete**:   Deletes the catalog. (This does not delete the backup file, nor the related values in the statistics.csv)
* **[Import](https://github.com/StephaneCouturier/Katalog/wiki/Catalogs#import)**:   Imports a catalog from another tool.

## Import
It is now possible to import all VVV physical volumes from one export file made using tabulation as separator.<br/>
Each VVV physical volume will become 1 catalog. <br/>
Limit: the source path and other info about the volume are not available in the export.
- In VVV, choose File / Export...,  and select TAB as Separator
- From Katalog, screen Catalogs: click the Import button and select the file created previously.

## Edit
It is generally recommended to Create a new catalog with the right initial settings: source path, file type, include Hidden Files, and storage, rather than modify the catalog file directly.

Pending new features in Katalog, this allows user to adjust manually:

Mandatory lines:

`<catalogSourcePath>`  + path of the source folder to be catalogued

`<catalogFileCount>` + number of files (usually calculated by Katalog)

`<catalogTotalFileSize>` + total size of the files (usually calculated by Katalog)

`<catalogIncludeHidden>` + true or false

`<catalogFileType>` + one of the values:  All, Audio, Image, Text, Video

`<catalogStorage>` + name_of_the_storage

`<catalogIncludeSymblinks>` + true or false

Changing catalogSourcePath, catalogIncludeHidden, catalogFileType, catalogIncludeSymblinks will only be visible regarding the files in the catalog, after running the Update on this catalog.
