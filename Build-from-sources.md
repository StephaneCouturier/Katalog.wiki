## Summary
This page provides guidance to build Katalog from source.

## Development environment for current version = Qt only
* Any platform (Linux, Windows, Apple) 
* Qt 6.2 which includes the IDE QtCreator.
* Katalog is using the .pro file and qmake (not cmake).
* When opening the .pro file, configure the project by selecting the Qt 6.2 kit.


## Development environment (draft for future use of KF5)
* Any Linux distribution with Plasma  (ex: www.opensuse.org, www.mageia.org, etc.)
* For Linux, KDE dev libraries:
  * https://community.kde.org/Get_Involved/development
  * https://community.kde.org/Guidelines_and_HOWTOs/Build_from_source/Install_the_dependencies
* Qt 5.15 which includes the IDE QtCreator.
* Katalog is using the .pro file and qmake (not cmake).
* For windows, the source code is ready, except one small step before compiling: from the mainwindow.ui, delete the Search_kcombobox_SearchText. (this comes from a KDE library) 
