## Summary
This page describes all the features of the **Virtual** screen and how to use them.
* A **Virtual** storage device is any non-physical drive or group used to link catalogs from different physical devices.
* Using them can help  to perform [Search](https://github.com/StephaneCouturier/Katalog/wiki/Search) or get [Statistics](https://github.com/StephaneCouturier/Katalog/wiki/Statistics) independently of the physical devices.

<a href="https://github.com/StephaneCouturier/Katalog/blob/katalog_master/images/screenshots/Virtual_screen.png"><img src="https://github.com/StephaneCouturier/Katalog/blob/katalog_master/images/screenshots/Virtual_screen.png" alt="Virtual screenshot" width="800"/></a>

## Features
### Virtual storage tree and items creation:
* Creating a Virtual storage tree requires to _Insert_ at least one _top item_. These top items will be created with the default name "Top item".
* It is then possible to _Add sub-items _to any Virtual storage item
* Each item can be renamed using the button _Edit_
* Each item can be deleted, given that it does not have sub-items nor cataloged assigned.
* The tree and items are stored in a csv file in the Collection folder. It is recommended to always use the UI to perform changes in the tree structure.



### Assign catalogs
* Select a catalog from the [Filters](https://github.com/StephaneCouturier/Katalog/wiki/Filters) panel or the [Catalogs](https://github.com/StephaneCouturier/Katalog/wiki/Catalogs) screen
* Select a Virtual storage item from the Virtual screen
* Click the button Assign

### Display assigned catalogs
* Click the checkbox _Display assigned catalogs_ to see assigned catalogs in the Virtual storage device tree.
* Uncheck this checkbox to only see the Virtual storage device tree without catalogs.

### Unassign catalogs
* Select a catalog from the Virtual screen and click the button Unassign,
* or Right click on a catalog from the Virtual screen and choose Unassign from the context menu.
* This only removes the association between the catalog and the virtual storage. The catalog can only be deleted from the [Catalogs](https://github.com/StephaneCouturier/Katalog/wiki/Catalogs) screen