Using Capture One Pro 9.

### FINALIZE IMAGE EDITS
1. Correct the orientation of each negative using the ROTATION & FLIP section under the Composition Tab
1. Correct Filenames and remove duplicates
1. Update the image settings to match the object size and exposure
    1. Under the Exposure Tab

        1. LEVELS and CURVES
            1. Make sure the Levels section is zeroed out.
            1. Invert the curves by moving the control points for both black and white vertically to their respective 
            opposite corners. So white moves down. Black moves up.

        1. EXPOSURE
           1. IF NEEDED. Increase/Decrease the Exposure so that the ‘black’ background of the inverted light table is close to Zero. BUT DO NOT let the emulsion of the negative become too dark or bleed into the background.

    1. Go to the Lens Tab 
        1. LENS CORRECTION section
            1. Profile: Canon EF 100mm f/2.8L Macro IS USM
            1. Chromatic Aberration -> OFF
            1. Hide Distorted Areas -> OFF
            1. Distortion -> 0%
            1. Sharpness -> 0%

        1. LCC Section
            1. Set to the appropriate LCC preset for the object size and focal distance
            1. Color Cast : ON
            1. Dust Removal: OFF
            1. Uniform Light: ON
            1. Uniform Light Percentage: 100%

    1. Under the Composition Tab
        1. CROP
            1. Ratio: Unconstrained
            1. Size : As Is

    1. Under the Details Tab
        1. SHARPENING
            1. Amount: 150
            1. Radius: 0.5
            1. Threshold: 1.0

        1. NOISE REDUCTION
            1. Luminance: 0
            1. Detail: 0
            1. Color: 0
            1. Single Pixel: 0

        1. ADD METADATA
            1. For each capture in a collection
    
    1. Under the  Info Tab
        1. KEYWORDS section
        1. Add the Accession Number for that collection
        1. Make sure ALL relevant images are selected when doing this.
        1. Example: ‘1985.0420’

### OUTPUT MASTER TIFF IMAGE

   1. Output Tab
        1. Select the Output Recipe “ TIFF 8bit Full Size ( GrayScale )”
        1. PROCESS RECIPE Section
        1. Basic Tab
        1. Format: TIFF
        1. 8 Bit
        1. ICC Profile: “Phase One G2.2”
        1. Adjustments Tab
        1. Disable Sharpening : OFF
        1. Ignore Crop: OFF
        1. Metadata Tab
        1. Include Rating: OFF
        1. Include Copyright: OFF
        1. Include GPS: OFF
        1. Include Camera Metadata: ON
        1. Include Keywords: ON

    1. OUTPUT LOCATION  Section
        1. Destination: Create or select folder within master ‘Output’ folder for this session that matches the capture folder naming convention of: ‘AccessionNumber + CollectionName” as given by RnR.

    1. OUTPUT NAMING Section
        1. Format: (Image Name) ** the output name should match the name given to the image during capture.

    1. PROCESS SUMMARY  Section
        1. Double check that the summary reflects the correct settings.
        1. If correct, press the  Process Button to start converting the selected images using this recipe.

    1. Output Tab
        1. This will allow you to check on any images being processed and what is in queue to be processed.
        1. You can also STOP the process queue from outputting files if you realize there was a mistake. 

# OUTPUT IS COMPLETE