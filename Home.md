Welcome to the RainbowSTORM wiki!

## About

RainbowSTORM is an open-source, user-friendly ImageJ/Fiji plug-in for end-to-end spectroscopic analysis and visualization of sSMLM data. RainbowSTORM provides a variety of spectroscopic processing and post-processing methods that allow users to calibrate, preview, and quantitatively analyze emission spectra acquired using a wide range of sSMLM systems and fluorescent molecules. For additional details, please review our user guide available in our publication's [supplementary data](https://academic.oup.com/bioinformatics/article/doi/10.1093/bioinformatics/btaa635/5871346#supplementary-data).


## Tutorials
* [Installation](https://github.com/FOIL-NU/RainbowSTORM/wiki/Installation) 
* [System Calibration](https://github.com/FOIL-NU/RainbowSTORM/wiki/System-Calibration)
* [sSMLM Analysis](https://github.com/FOIL-NU/RainbowSTORM/wiki/Analysis)
* [sSMLM Visualization](https://github.com/FOIL-NU/RainbowSTORM/wiki/Visualization)
* [Import sSMLM Results](https://github.com/FOIL-NU/RainbowSTORM/wiki/Import-sSMLM-Results)

## Features
- **User-Friendly:** RainbowSTORM provides an easy to use framework and a variety of automatic processing options for spectroscopic analysis.

- **Comprehensive Spectroscopic Calibration:** RainbowSTORM can be used to calibrate both grating-based and prism-based sSMLM systems

- **Spectroscopic Data Analysis:** RainbowSTORM provides analysis for 2D sSMLM images as well as 3D sSMLM images acquired using the astigmatism method. The RainbowSTORM sSMLM analysis platform relates each localization to its corresponding spectral image. RainbowSTORM's background subtraction module allows for thresholds to be automatically generated or user-defined. by default, RainbowSTORM's spectra processing module is optimized for processing far-red dyes which are commonly used for sSMLM, however, users can update the spectrum window to process a range of super-resolution dyes. Results of sSMLM analysis can be previewed and adjusted before analyzing the full dataset. Spectral images that overlap in space can be automatically removed. Running the sSMLM analysis extracts the line spectra from the spectral images and calibrates them using the calibration information. RainbowSTORM also calculates a range of spectral fields including spectral centroids, spectrum width, spectral photon counts, and spectral uncertainty.

- **Data Visualization:** The spectral images, line plot of the average line spectra, and scatter plots of the centroids versus the spectral photon counts are displayed on the visualization screen. RainbowSTORM also allows users to plot histograms of the spatial and spectral fields.

- **Spectroscopic Super-Resolution Image Rendering:** RainbowSTORM uses the spectral centroids and the coordinates of each localization to render Pseudo-colored super-resolution reconstructions. 

- **sSMLM Post-Processing:** After spectroscopic analysis has been performed, users can perform a variety of post-processing steps including drift correction, image quality analysis using Fourier correlation analysis, and generation of multicolor super-resolution images with channels classified based on the spectral centroids. The histograms of the spatial and spectral fields can be visualized and used to select specific segments localizations or remove outliers. Application of the post-processing filters updates the Pseudo-colored super-resolution reconstructions, spectral images, line plot of the average spectra as well as the centroid versus photon scatter plot. The original sSMLM data can be reloaded using RainbowSTORM's reset option.

- **sSMLM Summary:** RainbowSTORM keeps track of all post-processing methods which have been applied. Also, the average spectral photon counts, average spectral uncertainties and the number of localizations displayed are shown on the visualization screen.
