## Summary
This page describes all the features of the **Search** screen and how to use them.
* To Search for files, you need to have [created](https://github.com/StephaneCouturier/Katalog/wiki/Create) at least one catalog in your [collection](https://github.com/StephaneCouturier/Katalog/wiki/Collection).
* By default, the Search only filters results based on the text you entered in the line _Text_.
* When needed, you can refine or reduce the number of results using **multi criteria** at the same time: 
  * how to use this [search text (1)](https://github.com/StephaneCouturier/Katalog/wiki/Search#search-text-criteria),
  * which [catalog-s to search from (2)](https://github.com/StephaneCouturier/Katalog/wiki/Search#search-catalog-criteria),
  * and [file attributes (3)](https://github.com/StephaneCouturier/Katalog/wiki/Search#search-file-criteria) such as size or type.
* A [context menu (4)](https://github.com/StephaneCouturier/Katalog/wiki/Search#file-context-menu) (right click) on a file found will gives you many options to use the result of your search.
* and there are many [more features (5)](https://github.com/StephaneCouturier/Katalog/wiki/Search#other-features).

![search_1.05_v2.png](https://sourceforge.net/p/katalogg/screenshot/Search_1.05_v2.png)

## Search Text criteria
### "Text" is the place to type the text to be used for the search.
A word is here a group of characters separated from other ones by spaces.
It can be used to find folders, files, or files in certain folders.

### With
* _All Words_: a file or folder is returned if all the words in the Text.
* _Begin With_: only for the file name, the file name must start with the Text (including spaces between words)
* _Any word_: a file or folder is returned if one word of the Text is found 

### In
* File names only
* Folder names only
* Folder and File names

### Show folders only
Option to display folders only as results instead of the files.

### This text can be paste from the clipboard

### This text can also be "cleaned" from special characters 
Facilitating the search of key words from a copied/paste text.
List of characters removed by this function:  .  ,  _  - (  )  [  ]  {  } 


## Search File criteria
### Size
Set the range of file size by entering a number and unit for the minimum and maximum.

### Dates
Set the range of file modified date.

### File Types
* Image: .png .jpg .gif .xcf .tif .bmp .raw
* Audio: .mp3 .wav .ogg .aif
* Video: .wmv .avi .mp4 .mkv .flv .webm
* Text : .txt .pdf .odt .idx .html .rtf .doc .docx .epub

## Search Catalog criteria

## File context menu
* Open File
* Open Folder

Copy to clipboard some file information, with the example of the full path of a file: _/home/user/documents/filename.txt_
* Copy folder path:                  _/home/user/documents_
* Copy file absolute path:           _/home/user/documents/filename.txt_
* Copy file name with extension:     _filename.txt_
* Copy file name without extension:  _filename_

## Other features