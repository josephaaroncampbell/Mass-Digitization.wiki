Using Adobe Photoshop  +  Adobe Bridge  +  ImageMagick/Windows Batch Script

### SET UP LOCAL MACHINE
   1. Ensure there is enough physical disk space/memory to hold TRIPLE the amount of images you have.

    1. Create this folder directory:
        1. Parent Folder  ( ex: IMLS-NITRATES)
        1. Child Folder inside Parent Folder : “ArchiveMasters”
        1. Child Folder inside Parent Folder:  “ProductionMasters”
        1. Child Folder inside Parent Folder:  “Complete”

    1. Copy these files into the Parent Folder:  
        1. AutoGammaLevels-Nitrates.bat    
        1. createFolderFromList.bat   
        1. getmax.ps1     
        1. getMin.ps1    
        1. getpeak.ps1

    1. These files can be found at ## Insert GIT Repository Link 

    1. Copy the Master ‘.tif’ images and their containing folders created  from ‘Part Two: Output’ to your local computer into the child folder ‘ArchiveMasters’. 

    1. KEEP the folder structure of the nitrate collections intact. Each collection of images must be in its corresponding folder named for that collection or box.

    1. **YOU MUST DO THIS** : Recreate the folder structure of your nitrate collections inside of the ‘Complete’  and ‘ProductionMasters’ subfolder on your local machine. 
    1. This can be done by utilizing a batch file called ‘createFolderFromList.bat’.
        1. Double click the file and it will automatically create a mirror of the “ArchiveMasters” sub-folders in the Complete and ProductionMasters child folders.
        1. It will only copy the folder hierarchy, not the image files. 

  1. Now your local machine should have a Parent and Child folder structure like this:

    | (Parent) IMLS-NITRATES
    |     : (Child) ArchiveMasters    
    |     :     . 1971-0375_WashingtonDock  (contains source images)
    |     :     . 1979-0050_BairdWarner     (contains source Images)
    |     : (Child) ProductionMasters
    |     :     . 1971-0375_WashingtonDock  (empty folder)
    |     :     . 1979-0050_BairdWarner     (empty folder)
    |     : (Child) Complete
    |     :     . 1971-0375_WashingtonDock  (empty folder)
    |     :     . 1979-0050_BairdWarner     (empty folder)
    |     : AutoGammaLevels-NITRATES.bat
    |     : createFoldersFromList.bat
    |     : getMax.ps1   
    |     : getMin.ps1
    |     : getpeak.ps1
	 
### CREATE PRODUCTION MASTER DERIVATIVES

   1. Navigate to the ‘IMLS-NITRATES’ Parent folder using ‘Windows Explorer’
   1. Ensure that the ‘ArchiveMasters’ folder contains all the collections folders and respective images produced for the current batch. 
   1. Open the ‘ArchiveMasters’ folder in a separate window by
       1. Select the ArvhiveMasters Folder
           1. Right Click -> ‘Open in New Window’
           1. You should now have two open Explorer windows.
               1. IMLS-NITRATES parent folder
               1. ArchiveMasters sub-folder

    1. Select a single sub-folder inside the ‘ArchiveMasters’ folder 
        1. Ex: select “1971-0375_WashingtonDock”
    1. Drag and Drop the sub-folder icon onto the ‘AutoGammaLevels-Nitrates’ batch file 
    1. This will start the batch file and a Windows Command Prompt window will appear
	
 

 