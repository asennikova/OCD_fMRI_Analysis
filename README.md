=================================
Visualising Neurosynth OCD data using Python
=================================

 	Author: Anna Sennikova
 	Date of Completion: 19th of December
 	Course: Programming For Psychologists
 	Neurosynth concept: Obsessive-Compulsive Disorder (OCD)
 	Link to data: https://neurosynth.org/analyses/terms/disorder%20ocd/ 
 	Python version: 3.12.11

1.	**Description**

This project visualises 1) which brain regions are consistently active in studies covering Obsessive-Compulsive disorder, as well as 2) distribution of positive Z-statistics of used voxels via histogram. The neuroimaging data is publicly available, and is taken from Neurosynth. This code can in principle be used to map the spatial distribution and Z-score distribution for any term from Neurosynth database.

2.	**Table of Contents**

_Brain map.png_  -  Plotted map of OCD-related neuroimaging findings.

_Pull request.png_  -  Suggestion to peer's code with similar code.

_OCD_map.ipynb_  -  Main file with code, set up in Jupyter notebook.

_Z-scores distribution.png_  -  Histogram of voxels Z-scores.

_anatomical.nii.gz_  -  Anatomical image from Neurosynth, background for the brain map visualisation. 

_disorder ocd_uniformity-test_z_FDR_0.01.nii.gz_  -  Z-scores data data from Neurosynth, specific to OCD


3.	**Python packages**

os
glob 
nilearn 
nibabel
numpy
matplotlib


4.	**Running the project**

  I.	Download the anatomical MRI and OCD uniformity-test map from Neurosynth.
  
  II.	Place both files in the data folder that you will later run the Jupyter notebook from.
  
  III.	Set up a Python environment with the packages listed above.
  
  IV.	Open and run the Jupyter notebook.
  
  V.	The notebook will locate files, generate a brain map, and produce a histogram of positive voxel values.
  
