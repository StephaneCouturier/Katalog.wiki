Welcome to the Katalog wiki!

Katalog is a desktop application to catalog files from different sources or devices, to allow the user searching while the devices are not connected.

Roadmap:
0.x developing all possible features using simple lists of file names
1.x languages, installation, user experience,more file info (size ,date, etc.)
2.x statistics and other advanced features


### Available features

* Collection: 
    * Select the collection folder, where existing catalogs are, or where news ones should be created.
    * Open and view the contents of a catalog. A click on the file path/name will try an open if accessible.
    * Update a catalog (if its name was crated using the Generate from Path button).
  
* Create Catalog: select a device or folder, and create a catalog of the files.
    * Selection can be done by typing the path, selecting it from the tree below, or by selecting it after clicking on the ... button.
    * It is possible to limit it to contain certain types of files only (Audio, Video, Text, Images).
    * The name of the catalog will be used as a name for the file storing its file list. This name can be generated from the path of the device/folder (slash / are replaced by _ _ (double underscore) pending the development of a more flexible management of the name.

* Search Files:
    *  Search "All", or one particular catalog of the collection.
    *  Choose how the search should use the text entered.
    *  Choose if the text is to be searched in the filename only, in folders only (returning all files below independently), or the full file path
    *  Choose file type (Any, Audio, Image, Text, Video)
    *  Combine all this! 
    *  Results: A click on the file path/name will try an open it if accessible
    *  Export the results to a text file in the collection folder. If you rename it to .idx, it becomes a catalog that you can search again with more criteria! :)

please see the blog for new features: https://sourceforge.net/p/katalogg/blog/

### Not available, but workaround
* Create Catalog: there is an active "Update" button to renew the content of a catalog, but it relies on the catalog generated name. But cataloging the same folder and giving it the same name will act as an update, overwriting the previous file.
* Create Catalog: there is no import function, but any list of files stored as a text file with an extension ".idx" can be used if put into the same collection folder.
* Collection: to rename a catalog from the app is not available, but this can be done directly by renaming the file in the collection folder. 

### Other known limitations
* Only full file paths are stored (not size, dates, etc.) 
* Only available in English
* Hidden files are not included in the catalog process

### Requirements:
* Linux, breeze icons theme

### Story of Katalog
* Need for a tool to manage files on multiple drives, hoping to get more advanced features later,
* Potential integration with other KDE apps: Dolphin, Filelight, Krename,Kfind, Baloo
* Own project to learn C++, Qt, and KDE (hoping to contribute to more KDE apps later).