## Data Directory

This directory contains the input and intermediate datasets used in the glacial lake mapping workflow.

The original raster datasets and processed training data are not included in this repository because of file size and data distribution considerations.

### Directory structure

Sentinel2/ – Multispectral Sentinel-2 imagery used as input for the analysis.

Reference_Inventory/ – Reference glacial lake inventory raster used for comparison and model evaluation.

CNN_256_chips/ – 256 × 256 pixel image and mask chips generated for training, validation and testing of the U-Net segmentation model.

### Data access and preparation

To reproduce the workflow, obtain the required input datasets from their original sources and place them in the corresponding directories.

See the main project README for further information about the data sources, preprocessing and methodology.
