Using Adobe Photoshop  +  Adobe Bridge  +  ImageMagick/Windows Batch Script

### SET UP LOCAL MACHINE
⦁	On your local computer
⦁	Ensure there is enough physical disk space/memory to hold TRIPLE the amount of images you have.
⦁	Create this folder directory:
⦁	Parent Folder  ( ex: IMLS-NITRATES)
⦁	Child Folder inside Parent Folder : “ArchiveMasters”
⦁	Child Folder inside Parent Folder:  “ProductionMasters”
⦁	Child Folder inside Parent Folder:  “Complete”

⦁	Copy these files into the Parent Folder:  (1)  AutoGammaLevels-Nitrates.bat    (2) createFolderFromList.bat   (3) getmax.ps1     (3) getMin.ps1    (4) getpeak.ps1
⦁	These files can be found at CH-Media/PhotoLab/Documents/Coding/batchFiles/IMLS

⦁	Copy the ‘.tif’ images and their collections folders created  from ‘Part Two: Output’ to your local computer into the child folder ‘ArchiveMasters’
⦁	Use either method:
⦁	Use the Network Connection      -> “CH-MEDIA -> PhotoLab -> Internal Orders -> _PROJECTS -> IMLS-TEMP”
⦁	Use the External 4TB hard drive -> “ IMLS-NITRATES -> Archive-Master -> BATCH-XX”
⦁	KEEP the folder structure of the nitrate collections intact. Each collection of images must be in its corresponding folder named for that collection.

⦁	**YOU MUST DO THIS** : Recreate the folder structure of your nitrate collections inside of the ‘Complete’  and ‘ProductionMasters’ subfolder on your local machine. This can be done by utilizing a batch file called ‘createFolderFromList.bat’. Double click the file and it will create a mirror of the “ArchiveMasters”  subfolders

⦁	Now your local machine should have a folder structure like this:
| IMLS-NITRATES (parent)
|     | ArchiveMasters (child)
|     |     | 1971-0375_WashingtonDock   (contains source images)
|     |     | 1979-0050_BairdWarner	(contains source Images)
|     | ProductionMasters (child)
|     |     | 1971-0375_WashingtonDock	(empty folder)
|     |     | 1979-0050_BairdWarner	(empty folder)
|     | Complete (child)
|     |     | 1971-0375_WashingtonDock	(empty folder)
|     |     | 1979-0050_BairdWarner	(empty folder)
|     | Final (child )
|     | AutoGammaLevels.bat
|     | createFoldersFromList.bat
                                           |     | getMax.ps1… getMin.ps1… getpeak.ps1
	
Example:

 