## Load the sSMLM Images
* Open ImageJ
* Drag the sSMLM images into the ImageJ window or load the sSMLM images 

## Launch the RainbowSTORM sSMLM Analysis  Screen
* Select Plugins-> RainbowSTORM->sSMLM Analysis from the ImageJ menu

![Analysis Screen Example](https://github.com/FOIL-NU/RainbowSTORM/blob/master/rs-ij-plugin-v1/GIFs/WF_8_2.png)

## Camera Setup
* Set the camera parameters
  * Camera pixel size in nanometers
  * Conversion factor between photons and digital units
  * The base-level offset of the camera in digital units
  * Electron multiplier gain of the camera 

## Crop sSMLM Image
* Use the Rectangular Selection tool from ImageJ's toolbar to select the spatial image in the sSMLM image or manually input the parameters of the rectangle into the text fields(initial x position, initial y position, rectangle width, and rectangle height) on the sSMLM Analysis screen
* Press the 'Crop sSMLM Image' button on the sSMLM Analysis screen to separate the sSMLM images into spatial and spectral images
* Press the 'Save Parameters' button to save the camera setup and cropping parameters (optional)- use an appropriate name to prevent overwriting other RainbowSTORM files
 
## Spatial Analysis
* Open ThudenSTORM
* Make sure the camera settings used in ThunderSTORM and RainbowSTORM are the same
* Analyse the spatial images using ThunderSTORM 
* Export the results (don't overwrite any of the previously saved files) 
* Required ThunderSTORM fields:
  * frame: the frame of each localization
  * x: the x position of each localization
  * y: the y position of each localization
  * intensity (photons): total photons of the fitted blinking event in the spatial domain
  * sigma (spatial sigma): the standard deviation of the fitted emission event in the spatial domain
  * uncertainty (localization uncertainty): the estimated uncertainty in the lateral position of each fitted emission events
* For three-dimensional images the sigma field will be replaced by the following fields:
  * z: the axial position of each localization
  * sigma1 (spatial sigma1): the standard deviation of the fitted emission event in the spatial domain along the lateral axis for 3D sSMLM images
  * sigma2 (spatial sigma2): the standard deviation of the fitted emission event in the spatial domain along the axial axis for 3D sSMLM images
* (Optional) Select the 'Drift Correction' tab. Check the save to file checkbox, provide a filename and set the drift correction parameters. Press the apply button to apply and save the drift correction file. 
* Close ThunderSTORM 

## Visualization Settings
* Set the reconstruction method (scatter plot, averaged gaussian image) and magnification for the image reconstruction on  the sSMLM Analysis Screen

## Load spatial and calibration information
* Load ThunderSTORM results into RainbowSTORM
* Load Calibration Information into RainbowSTORM

## Background Subtraction
* For automatic global background threshold selection:
  * Check the 'Automatic Background Subtraction' checkbox
  * Press the 'Subtract' button
* For manual global background threshold:
  * Uncheck the 'Automatic Background Subtraction' checkbox
  * Input the digitized pixel value from the sample background 
  * Press the 'Subtract' button

## Spectroscopic Analysis
* Set the processing parameters (Default settings are optimized for Far Red dyes e.g. Alexa Fluor 647 with spectral centroids ranging from 670 nm to 700 nm):
  * Input spectrum window range (recommended range for spectral centroid estimation 100-150 nm)
  * Check the 'Remove Overlapping Spectra' checkbox to excluded localizations with overlapping spectra (optional)
  * For advanced settings, check the 'Advanced Settings' checkbox:
    * Spectrum width:
      * For automatic spectrum width measurements, check the 'Fit Spectrum Width' checkbox
      * For user-defined spectrum width
        * Uncheck the 'Fit Spectrum Width' checkbox 
        * Manually input the average spectrum width of the dye being used
     * Localization pixel shift defines the number of pixels to cover the point spread function. The input range is from 1 to 3
     * The Y-compensation field corrects differences between the spectral and spatial images of each localization along the y-axis. The input range is from -5 to 5.

* Preview the results of the spectroscopic analysis for individual localizations (optional)
* Press the 'Run Analysis' to calculate the results of the spectroscopic analysis for all localizations



