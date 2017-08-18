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
    1. The automated gamma and level correction will take some time. Once it is finished you should have a mirror of the ‘ArchiveMasters’ folder inside the ‘Complete’ folder that contains all the edited image files in their respective folders. 
    1. Spot Check that some of the collections folders in the ‘Complete’ folder contain the appropriate images before moving on. 
    1. With the images processed it is time to apply a CROP. 
    1. Open Adobe Bridge CC  
        1. Navigate to the folder ‘Complete’ held within your parent folder for this batch
        1. You should see the collection folders listed or in thumbnails as shown
        1. Open the first folder in the list by double clicking on its icon
        1. Select all the images by pressing ‘CTRL + A’ on the keyboard
        1. Hover your mouse over an image and ‘Right-Click’ - >” Open in Camera Raw..”
        1. This will open the Adobe Camera Raw interface
        1. Near the middle of the Tool Icon bar at the top middle of the interface, Select the Crop Tool    
            1. The goal is to crop into the negative, just inside the exposed emulsion, removing the empty background and negative substrate data. 
            1. Just click and drag the mouse from one corner to the opposite to create a crop mask. For example, click and drag the crop tool from the top left corner to the bottom right corner.
            1. Any pixel that will be deleted by the crop will be overlaid with a gray mask 
        1. Make any fine tune adjustments to the image tone or contrast using the Basic tab  to the right of the image preview under the histogram.
            1. DO NOT let the White or Black RGB values clip  on the histogram
            1. The goal of running the autoGammaLevel script was to limit any adjustments you would have to do here. 
        1. IF the script produced unsatisfactory results, then rate the image in the left thumbnail view with One ‘Star’
        1. Simply select the image thumbnail on the left of the interface
            1. Then click the far left ‘dot’ shown under the thumbnail, above the file name. 
            1. This is the first star of five
        1. Complete this process for the remaining images opened in Adobe Camera Raw.
        1. When all images have been cropped and fine-tuned Right Click one of the thumbnails and click ‘Select All’
        1. Then in the bottom Left of the Adobe Camera Raw interface, click [Save Images]
            1. This will bring up the ‘Save Options’ dialogue 
                1. Destination: 
                    1. Select ”Save in New Location” from the drop down list
                    1. Click  [Select Folder…]
                    1. Navigate to the ‘ProductionMasters’ folder
                    1. Select the correct collections folder for this set of images being edited inside the ‘ProductionMasters’ folder. It should have the same name as the Archive Masters folder.
                1. File Naming
                    1. Document Name  
                        1. Plus the suffix  ‘_pm’
                        1. Example: i094321_pm.tif
                1. Format
                    1. TIFF
                    1. MetaData : ALL
                    1. Compression: NONE
                1. Color Space
                    1. EPSON Gray – Gamma 2.2
                    1. Depth : 8bit
                    1. Intent: Perceptual
                1. Image Sizing
                    1. Default Size
                    1. Resolution: 600 ppi
                1. Output Sharpening -> OFF
            1. Double check your settings.
            1. Click  [Save]  in the top right corner
            1. Repeat this entire process for every collections folder within the ‘Complete’ folder. 
            1. Once the images are saved, recreate the images you tagged as unacceptable via the One Star Rating from their Archive Master manually. Save them back into their respective location.	

### FINALIZE ARCHIVE MASTER DERIVATIVE

1. Open Adobe Photoshop CC    
    1. Make the Photoshop window as small as possible by Click and Dragging the bottom right corner towards the top left. 
    1. This will speed up the automation, as Photoshop will not have to draw the image to the screen.

1. Open Adobe Bridge CC   
    1. Navigate to the ‘ArchiveMasters’ child folder.
    1. In the top menu bar select View -> ‘Show Items from Subfolders’
    1. This will pull the thumbnails of all the images held within the collections folders into the current view. Just wait for ALL images to be represented before moving on.
    1. Once the images load, Select all the ‘.tif’ image thumbnails
    1. Confirm the number of images selected is correct. Adobe bridge gives this information at the bottom left of its interface.

    1. In the top menu bar select Tools ->  Photoshop ->  Batch
    1. This will open the ‘Batch’ dialogue for Photoshop CC
        1. Set: Chicago History Museum
        1. Action: ‘addTarget-Crop-2016’
            1. This action runs two scripts
                1. **JAC-AutoCrop.jsx** : crops the image leaving 1/8th inch border around negative. 
                1. **JAC-Add-Digital-Reference.jsx** : adds a digital reference to the image. 
        1. Source: Bridge
        1. Override Action “Open” Commands: OFF
            1. Include All Subfolders: OFF
            1. Suppress File Open Options Dialogs: ON
            1. Suppress Color Profile Warnings: ON
            1. Destination: Save and Close
            1. Override Action “Save As” Commands: OFF
            1. Press  [OK] to start the Automation 



 
	 

 