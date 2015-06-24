# Getting Started #
This guide attempts to explain how _meticumedia_ works and how to use it. This is done primarily through examples. These example may not match exactly what you will need to setup _meticumedia_, but should give a general understanding of the application.

It should be noted that some of the screenshots may be slightly out of date.

## Folder Hierarchy ##
_meticumedia_ organizes media files for both TV and movie files into a similar hierarchy. There are two folder types that are common to both:
  * Content Folders: Folder containing all sub-folders and files for a single TV show or movie
  * Root Folders: Folder containing content folders and/or other root folders (child root folders)

Root folders are specified in the setting under the 'TV Root Folders' and 'Movie Root Folders' tabs. _meticumedia_ will assume that all sub-folders of a root folder are content folders unless they are marked as child root folders. All content folders will be analyzed and _meticumedia_ will attempt to match each folder to a movie or TV show based on the root folder type.

For TV shows, _meticumedia_ will organizes the episode files within each content folder (TV show folder) into separate season folders. Season folders will be automatically created as needed based on the episode files in the show folder.

Note that the folder hierarchy specified here is how _meticumedia_ organizes the media files on your PC. It is not necessary to have your folders setup like this before running _meticumedia_, as it will do this for you.

If your TV and/or movie folders are currently very unorganized (i.e. no folder structure) it is suggested that you simply create new root folders for each, set those as your root TV/movie folders, and specify your existing TV/movie folders as scan directories (more information those later). _meticumedia_ will then be able to move the files over.

## TV Example ##
Below is a simple TV folder/file hierarchy example:
  * C:\TV Series\
    * 30 Rock\
      * Season 1\
        * 30rock.s01e01.hdtv.avi
    * Arrested Development\
      * Arrested development  - 101 - Pilot.avi
    * Frank Herbert's Dune\
      * dune.s01e01.avi
    * The Wire\
      * Season 2\
        * The.wire.s02e01e02.avi

In this example 'C:/TV Series' is the root TV folder; all the user would need to do is specify it as a root folder as follows:
  1. Open the settings<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_1.png' /><br>
<ol><li>Select the TV Folders Tab<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_2.png' /><br>
</li><li>Click the 'Add' button<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_3.png' /><br>
</li><li>Select the 'C:/TV Series' folder and click 'OK'<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_4.png' /><br>
</li><li>The folder should now appear in the list. Click 'OK'<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_5.png' /><br></li></ol>

Now that the root folder has been specified, <i>meticumedia</i> will begin analyzing the new TV folder. On the 'TV Shows' tab the progress bar will indicate it's progress in updating the folder.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample2_1.png' />


Once the updating is complete the content (show) folders will appear in the list in the TV shows tab:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample2_2.png' />

<i>meticumedia</i> has successfully identifies 3 out of the 4 shows in the TV folder. For the show 'Frank Herbert's Dune' it was unable to match it to the online database, as such it is highlighted red. This show can be specified as follows:<br>
<ol><li>Right-click on the 'C:\TV Series\Frank Herbert's Dune' item and select 'Edit' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample3_1.png' /><br>
</li><li>The TV show editor will appear with the search display. Click 'Search'. (Please be patient as it can take some time to do search, depending on the response time of the server) <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample3_2.png' /><br>
</li><li>Select the correct show 'Dune' from the list and click 'Set' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample3_3.png' /><br>
</li><li>The show is now properly set. Click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample3_4.png' /><br></li></ol>

The show folder is now properly identified in the TV shows list: <img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample3_5.png' />


Clicking on any of the shows in the list will load it's episodes into the list below:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_1.png' />


The episodes for the show are displayed in the list. Notice that when the show Dune is select the episode file 'dune.s01e01.avi' that is in the folder was found and matched to the first episode, but the other 2 episode are flagged as missing.<br>
<br>
Now that all the TV show folders are setup, we can start organizing those folders. Go to the 'Scan' tab, select the 'TV Missing/Rename' option, and click Run. This scan analyzes the TV show folders and looks for episodes that are missing and episodes that need to be organized.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_2.png' />


The progress bar will update as it performs the scan. Once the scan is complete the results will be placed in the list below.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_3.png' />


The scan has identified TV episode files that need to be renamed, as well as all the episodes that are missing for all shows. The missing episodes are for informational purposes for the user, by default there is no action to be performed for these items. (The user can right-click and select locate to identify the location of the episode on their computer if applicable.) To hide that missing episode, uncheck the 'None' check box under 'Action Filter'.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_4.png' />


There are now 5 rename actions which are in the list. 4 of these items are episode file renames; <i>meticumedia</i> formats all episode file names in the format specified in the settings. By default this format is:<br>
<show name> - sXXeYY - <episode title><br>
<br>
For the file '30rock.s01e01.hdtv.avi' it is proposing to rename the file to '30 Rock - s01e01 - Pilot.avi'. Note that meticumedia will detect double episode files and name them accordingly; the file 'The.wire.s02e01e02.avi' will be renamed to 'The Wire - s02e01e02 - Ebb Tide & Collateral Damage.avi'.<br>
<br>
If you prefer a different format for TV file names it can be specified in the settings in the 'TV File Name' tab.<br>
<br>
The 5th proposed action in the list is renaming the folder 'Frank Herbert's Dune' to 'Dune'. <i>meticumedia</i> will propose actions to format the TV show folder names to match the name of the show found in the database.<br>
<br>
All of the items in this list are simply proposed actions. By default items with an action are checked, but the user can uncheck any items they do not wish to have done. In this example we will leave all items checked.<br>
<br>
Now, to actual perform the actions click the 'Add Checked To Queue' button:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_5.png' />


<i>meticumedia</i> will automatically move to the 'Queue' tab where all of the items will be added:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_6.png' />


The queue progress bar will indicate the progress of each item in the list. Once an item has been completed it will be removed from the list.<br>
<br>
All completed action will be logged for future reference. Simply go to the 'Log' tab to see a history of all the actions performed:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample4_7.png' />

<h2>Movie Example</h2>
Below is a simple movie folder/file hierarchy example:<br>
<ul><li>C:\Movies\<br>
<ul><li>donniedarko\<br>
<ul><li>donniedarko.avi<br>
</li></ul></li><li>Home Alone\<br>
<ul><li>home.alone.xvid.720p.mp4<br>
</li></ul></li><li>Star Wars\<br>
<ul><li>Star Wars Episode I The Phantom Menace\<br>
<ul><li>Sw.ep1.avi<br>
</li></ul></li><li>Star Wars Episode II Attack of the Clones\<br>
<ul><li>Sw.ep2.avi<br>
</li></ul></li></ul></li><li>Top Gun\<br>
<ul><li>Tg.cd1.avi<br>
</li><li>Tg.cd2.avi<br>
</li></ul></li><li>Harold.and.kumar.go.to. white.castle.2004.dvdrip.mkv<br>
</li><li>Ted.720p.avi</li></ul></li></ul>

Setting up these folders is slightly more complicated than in the TV example, because there are 2 root folders in this case 'C:\Movies' and 'C:\Movies\Star Wars'. The 'Star Wars' folder is a child root folder of 'C:\Movies' and must be setup as such. If this is not done, <i>meticumedia</i> will assume that 'Star Wars' is a single movie and with deal with it as such.<br>
<br>
To setup these folders in the settings do the following:<br>
<ol><li>Open the settings <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_1.png' /><br>
</li><li>Select the 'Movie Folders' Tab <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample1_1.png' /><br>
</li><li>Click the 'Add' button <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_3.png' /><br>
</li><li>Select the 'C:/Movies' folder and click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample1_3.png' /><br>
</li><li>The folder should now appear in the list. Click on it, and then hit the 'Add Subfolder' button.<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample1_4.png' /><br>
</li><li>Select the 'Star Wars' folder and click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample1_5.png' /><br>
</li><li>'Star Wars' will now appear as a child of 'C:/Movies'. Click 'OK'<br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample1_6.png' /><br></li></ol>


Now that the movie root folders have been specified <i>meticumedia</i> will begin analyzing the new folders. On the 'Movies' tab the progress bar will indicate it's progress in updating the folder.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample2_1.png' />


Once the updating is complete the content folder will appear in the list of Movies:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample2_2.png' />


<i>meticumedia</i> has successfully identifies 4 out of the 5 movie folder. For the show 'donie darko' it was unable to match it to the online database (due to there being no space in the folder name), as such it is highlighted red. This movie can be specified as follows:<br>
<ol><li>Click on the 'C:\Movies\donniedarko'  item and select 'Edit' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample3_1.png' /><br>
</li><li>The Movie editor will appear with the search display. Add a space in the text to change it to 'donnie darko'. Click 'Search'. (Please be patient as it can take some time to do search, depending on the response time of the server) <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample3_2.png' /><br>
</li><li>Select the correct show 'Donnie Darko' from the list and click 'Set' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample3_3.png' /><br>
</li><li>The movie is now properly set. Click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample3_4.png' /><br></li></ol>

The show folder is now properly identified in the TV shows list:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample4_1.png' />


Now that all the Movie content folders are setup, we can start organizing those folders. Go to the 'Scan' tab, select the 'Movie Folder Check', and click Run. This scan analyzes the Movie folders and looks for files that aren't in a content folder and for files and folders that need to be renamed.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample4_2.png' />

The progress bar will update as it performs the scan. Once the scan is complete the results will be placed in the list below.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample4_3.png' />


There are organizational items in the list for all levels in the movie hierarchy. Content folders are renamed with a consistent format, which is:<br>
<br>
<Movie Name> (<Release Year>)<br>
<br>
Movie files within the content folders are also renamed in a user-defined format. The default format is:<br>
<br>
<Movie Name> [<Release Year>][<Video Resolution>][<File Part>]<br>
<br>
If the resolution or file part is unknown or not applicable that section is left out. If you wish to change this format, it can be edited in the Settings in the 'Movie File Name' tab.<br>
<br>
The other organization action in the list is for the movie files that are directly in the root folder. <i>meticumedia</i> will attempt to match these files to a movie. For files that are matched, the proposed action is to create a content folder for it, format the file name, and move the file into the folder.<br>
<br>
For the example hierarchy the proposed actions are:<br>
<ul><li>C:\Movies<br>
<ul><li>donniedarko\ - rename to 'Donnie Darko (2001)'<br>
<ul><li>donniedarko.avi - rename to 'Donnie Darko <a href='2001.md'>2001</a>.avi'<br>
</li></ul></li><li>Home Alone\ - rename to 'Home Alone (1990)'<br>
<ul><li>home.alone.xvid.720p.mp4 - rename to 'Home Alone <a href='1990.md'>1990</a><a href='720p.md'>720p</a>.mp4'<br>
</li></ul></li><li>Star Wars\<br>
<ul><li>Star Wars Episode I The Phantom Menace\ - rename to 'Star Wars Episode I The Phantom Menace (1999)'<br>
<ul><li>Sw.ep1.avi - rename to 'Star Wars Episode I The Phantom Menace <a href='1999.md'>1999</a>.avi'<br>
</li></ul></li><li>Star Wars Episode II Attack of the Clones\ - rename to 'Star Wars Episode II Attack of the Clones (2002)'<br>
<ul><li>Sw.ep2.avi - rename to 'Star Wars Episode II Attack of the Clones <a href='2002.md'>2002</a>.avi'<br>
</li></ul></li><li>Top Gun\ - rename to 'Top Gun (1986)'<br>
<ul><li>Tg.cd1.avi - rename to 'Top Gun <a href='1986.md'>1986</a><a href='cd1.md'>cd1</a>.avi'<br>
</li><li>Tg.cd2.avi - rename to 'Top Gun <a href='1986.md'>1986</a><a href='cd2.md'>cd2</a>.avi'<br>
</li></ul></li></ul></li><li>Harold.and.kumar.go.to. white.castle.2004.dvdrip.mkv - create folder 'Harold and Kumar Go To Whitecastle (2004)', move this file into folder, and rename it to 'Harold and Kumar Go To Whitecastle <a href='2004.md'>2004</a>.mkv'<br>
</li><li>Ted.720p.avi - create folder 'Ted (2012)', move this file into folder, and rename it to 'Ted <a href='2012.md'>2012</a><a href='720p.md'>720p</a>.avi'</li></ul></li></ul>

To perform these actions, click the 'Add Checked to Queue' button:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample4_4.png' />


<i>meticumedia</i> will automatically move to the 'Queue' tab where all of the items will be added:<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/MovieExample4_5.png' />

The queue progress bar will indicate the progress of each item in the list. Once an item has been completed it will be removed from the list.<br>
<br>
All completed action will be logged for future reference. Simply go to the 'Log' tab to see a history of all the actions performed.<br>
<br>
<h2>Scan Folder</h2>
Scan folders are folders that can be scanned for new TV and/or movie files. Typically this is your 'Downloads' folder, or any folder where new media files will be placed temporarily before they are moved into the appropriate TV or movies folder. <i>meticumedia</i> can perform scans of these folders, which analyzes each file in the directory, attempts to match it to a movie or TV show, and proposes an action to move (or copy) those files to a TV or movie folder with the file name formatted nicely.<br>
<br>
The TV/movie folder that will be chosen to move files to is the one that is set to the default in the settings. The folder will be highlighted in blue to indicate that it is the default.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolder1.png' />


To set a different folder as the default select it in the list (in the 'Movie Folders' or 'Tv Folders' tabs in the settings), check the 'Default' check box, click 'Update' and then click 'OK':<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolder2.png' />

<h2>Scan Folder Example</h2>
In this example the directory 'C:\Downloads' is the directory where new TV and movie files are placed when downloaded. To setup this folder as a scan directory the user would do the following:<br>
<ol><li>Open the settings <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/TvExample1_1.png' /><br>
</li><li>Select the 'Scan Folders' Tab <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample1_1.png' /><br>
</li><li>Click the 'Add' button <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample1_2.png' /><br>
</li><li>Select the 'C:\Downloads' folder, and click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample1_3.png' /><br>
</li><li>The new folder will appear in the list of folders. Click 'OK' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample1_4.png' /><br></li></ol>

In this example the scan folder will have the following files in it:<br>
<ul><li>30.Rock.S01E02.HDTV.x264-LOL.avi<br>
</li><li>Seinfeld.S09E23E24.HDTV.x264-LOL.avi<br>
</li><li>Seven Psychopaths 2012 720p BRRip AC3 x264 Blurg.mkv<br>
</li><li>sw.ep3.cd1.avi<br>
</li><li>sw.ep3.cd2.avi<br>
</li><li>thematrix.xvid.avi<br>
</li><li>thewire.203.hdtv-lol.mp4</li></ul>

To run a scan on the scan folder, go to the 'Scan' tab, selected the 'Directory Check' option, and click 'Run':<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample2_1.png' />


The progress bar will update as it performs the scan. Once the scan is complete the results will be placed in the list below.<br>
<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample2_2.png' />


Below is a summary of the proposed actions:<br>
<ul><li>30.Rock.S01E02.HDTV.x264-LOL.avi - Move into the existing folder for the show '30 Rock' (setup in earlier TV folder example) and rename it '30 Rock - s01e02 - The Aftermath.avi'<br>
</li><li>Seinfeld.S09E23E24.HDTV.x264-LOL.avi - Rename the file to 'Seinfeld - s09e23e24 - The Finale (1 & 2).avi', create a folder for it in 'C:\TV Series' (the root TV folder set as default in settings), and move it there (the show 'Seinfeld' was not previously setup as a show, but <i>meticumedia</i> was still able to identify it and propose actions accordingly)<br>
</li><li>Seven Psychopaths 2012 720p BRRip AC3 x264 Blurg.mkv - Rename the file to 'Seven Psychopaths <a href='2012.md'>2012</a><a href='720p.md'>720p</a>.mkv', create a folder for it in 'C:\Movies' (the root movie folder set as default in settings), and movie it there<br>
</li><li>sw.ep3.cd1.avi - <i>meticumedia</i> was unable to identify this file, no action proposed<br>
</li><li>sw.ep3.cd2.avi - <i>meticumedia</i> was unable to identify this file, no action proposed<br>
</li><li>thematrix.xvid.avi - Rename the file to 'The Matrix <a href='1999.md'>1999</a>.mkv', create a folder for it in 'C:\Movies' (the root movie folder set as default in settings), and movie it there<br>
</li><li>thewire.203.hdtv-lol.mp4 - Move into the existing folder for the show 'The Wire' (setup in earlier TV folder example) and rename it 'The Wire - s02e03 - Hot Shots.avi'</li></ul>

The 2 items that <i>meticumedia</i> was unable to match are the first and second part of the Star Wars Episode III movie. It was unable to match to them because of the abbreviation of the movie name. Action for these items can be specified manually as follows:<br>
<ol><li>Right-click on the 'sw.ep3.cd1.avi' item and select 'Edit Action' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_1.png' /><br>
</li><li>The Scan Item Modifier window will appear. Select the 'Move' action option and the 'Movie' Category' option. <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_2.png' /><br>
</li><li>In the movie area: enter 'star wars episode 3' into the movie search field and click the 'Search' button <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_3.png' /><br>
</li><li>Select the 'Star Wars: Episode III' item and click 'Set' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_4.png' /><br>
</li><li>The movie is now set. Click the 'OK' button <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_5.png' /><br>
</li><li>The move action set will now be shown in the scan items list. The item 'sw.ep3.cd2.avi' has automatically been updated to match the changes made to the 'sw.ep3.cd1.avi' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample3_6.png' /><br></li></ol>

The 2 items have been set to create a folder in the 'C:\Movies' root folder (because it is the default), but we want to put this in the 'C:\Movies\Star Wars' root folder. To change the root folder do the following:<br>
<ol><li>Select both Star  Wars items (click on the first one, hold the 'Ctrl' button on your keyboard, and then click on the second one) <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample4_1.png' /><br>
</li><li>Right click on one of the selected item, mouse over the 'Set Destination Movie Folder' and click 'C:\Movies\Star Wars' <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample4_2.png' /><br>
</li><li>The items will now create their content folders in the proper root folder <br><img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample4_3.png' /><br></li></ol>


Now that all the scan folder items are properly set, we want to perform the actions. To perform the actions, click the 'Add Checked to Queue' button (making sure that all the items are checked):<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample4_4.png' />


<i>meticumedia</i> will automatically move to the 'Queue' tab where all of the items will be added:<br>
<img src='https://github.com/Garreye/meticumedia/wiki/Images/GettingStarted/ScanFolderExample4_5.png' />


The queue progress bar will indicate the progress of each item in the list. Once an item has been completed it will be removed from the list.<br>
<br>
All completed action will be logged for future reference. Simply go to the 'Log' tab to see a history of all the actions performed.