## **Welcome to the wiki of Katalog**

Katalog is a desktop application to manage catalogs of files:
- catalog from different sources or devices,
- search files even when the devices are disconnected,
- access and statistics,
- currently designed for Linux Plasma

### [Get Katalog!](https://github.com/StephaneCouturier/Katalog/releases/download/v0.10.1/Katalog_0.10.1)

Screenshots:

<a ref="https://sourceforge.net/p/katalogg/screenshot/search_0.10.1.png"><img src="https://sourceforge.net/p/katalogg/screenshot/search_0.10.1.png" alt="search screenshot" width="500"/></a>

<a ref="https://sourceforge.net/p/katalogg/screenshot/create_0.10.png"><img src="https://sourceforge.net/p/katalogg/screenshot/create_0.10.png" alt="create screenshot" width="250"/></a>
<a ref="https://sourceforge.net/p/katalogg/screenshot/collection_0.10.png"><img src="https://sourceforge.net/p/katalogg/screenshot/collection_0.10.png" alt="collection screenshot" width="250"/></a>
<a ref="https://sourceforge.net/p/katalogg/screenshot/statistics_0.10.png"><img src="https://sourceforge.net/p/katalogg/screenshot/statistics_0.10.png" alt="collection screenshot" width="250"/></a>
<a ref="https://sourceforge.net/p/katalogg/screenshot/statistics_0.10.png"><img src="https://sourceforge.net/p/katalogg/screenshot/statistics_0.10.png" alt="screenshot" width="250"/></a>

Roadmap
* v0.x (current) English, stabilization of storing data for long term support.
* v1.x languages, installation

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


### Not available, but workaround
* Create Catalog: there is no import function yet, but any list of files stored as a text file with an extension ".idx", can be used and manually adapted if put into the same collection folder.

### Other known limitations
* Only available in English

### Requirements:
* Linux with Plasma

### Story of Katalog
* Need for a tool to manage files on multiple drives, hoping to get more advanced features later,
* Potential integration with other KDE apps: Dolphin, Filelight, Krename,Kfind, Baloo
* Own project to learn C++, Qt, and KF5