## Load Calibration Images
* Open ImageJ
* Drag the calibration images into the ImageJ window or load the calibration images 
* For calibration images of fluorescent beads, select and crop a single fluorescent bead and its spectrum for calibration 

## Launch the RainbowSTORM Calibration Screen
* Select Plugins-> RainbowSTORM->sSMLM Calibration from the ImageJ menu

## Calibrate Images
* Double click on the line plot displayed in the uncalibrated spectrum graph to update the value of the current peak value text field starting with the first peak representing the spatial peak position). See example below:

![Calibration Example](https://github.com/FOIL-NU/RainbowSTORM/blob/master/rs-ij-plugin-v1/GIFs/calibration.gif)

* Press the 'Set' button to update the activated text field
* Use the 'Previous' and 'Next' buttons to change which text field is activated. The activated text field is highlighted in green.
* All fields can also be manually updated
* Update the correlated wavelength values. See an example of the correlated wavelengths for the test calibration images from a calibration lamp below:

![Calibration Lamp Example](https://github.com/FOIL-NU/RainbowSTORM/blob/master/rs-ij-plugin-v1/GIFs/Figure%20T1.png)

* Select the type of calibration source (calibration light source or  fluorescent beads)
* Select the dispersive element and corresponding fitting method (grating: 1st order fitting, prism: 2nd order fitting, prism: 3rd order fitting)
* Press the 'Calibrate' button
* Save the resulting pixel positions, corresponding wavelength information, and fitting method
* Close the RainbowSTORM Calibration screen