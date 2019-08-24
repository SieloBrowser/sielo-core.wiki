Sielo core roadmap
==================

Summary
-------

Sielo browser has a complex architecture and it is impossible to work around the project without tasks. Here is the up-to-date roadmap of Sielo with tasks to accomplish for each version of the browser.

Legend of annotations:

|           Mark           | Description           |
| :----------------------: | :-------------------- |
|    :white_check_mark:    | Not started           |
| :hourglass_flowing_sand: | Going work            |
|    :heavy_check_mark:    | Initial task finished |
|         :muscle:         | Improving task        |

Themes
------

 * `database` : Work around data management / database
 * `network` : Work around network system
 * `communication` : Internal communcation between modules
 * `adaptation` : Adapt external tool to work with the project

`0.1`: Initial usable release
------------------------------

 * :hourglass_flowing_sand: Make abstraction layer between SQLite and system `database`
 * :hourglass_flowing_sand: Implements history system `database`
 * :white_check_mark: Implements download history system `database`
 * :white_check_mark: Implements settings system `database`
 * :white_check_mark: Make an interface between the first web engine and the browser `communication` `adaptation`
 * :white_check_mark: Make an interface between the core and the user interface `communication`

`0.2`: Module management system
--------------------------------

 * :white_check_mark: Make an interface between the core and modules `communication`
 * :white_check_mark: Redirect network flux in core in order to modify it from modules `network` `communication`

`0.3`: Synchronisation & Online services
-----------------------------------------

 * :white_check_mark: Make synchronisation system between the browser and online server `network` `communication`
 * :white_check_mark: Make a backup and recovery system for data `network` `database`

`1.0`: Version managed release
-------------------------------

 * :white_check_mark: Make packet manager for browser and modules that manage modules, core and user interface. The packet manager needs to work as a service/daemon in order to be transparent for the user.
