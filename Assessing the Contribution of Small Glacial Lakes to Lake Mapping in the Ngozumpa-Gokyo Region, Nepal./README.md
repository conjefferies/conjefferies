# Assessing the Contribution of Small Glacial Lakes to Lake Mapping in the Ngozumpa-Gokyo Region, Nepal

## Project Preview

This project investigates the contribution of small glacial lakes to lake mapping in the Ngozumpa-Gokyo region of Nepal, using Sentinel-2 satellite imagery, NDWI thresholding and a U-Net convolutional neural network.

The analysis examines how lake size influences detection performance and the representation of lake abundance and spatial distribution.

#### Study Area
![Study Area Map](https://drive.google.com/thumbnail?id=1wVf3yOawbXeYvDwzTQJEQtZpfjfRIAJd&sz=w1000)
![View of Lakes](https://drive.google.com/thumbnail?id=1u00DfofXqbEpqkXxjkodX35Bfj6aCqVc&sz=w1000)

#### CNN and NDWI compared to DOI
![NDWI vs DOI](https://drive.google.com/thumbnail?id=1jkkTnf9BwMVzJ-OKA1d3b9qu1QmCGFH7&sz=w1000)
![CNN vs DOI](https://drive.google.com/thumbnail?id=10uyKZNPdhlGPWDh37jQQQO73RQ7JSfRJ&sz=w1000)

#### Lake Detection by Size
![Lake detection performance by lake size](https://drive.google.com/thumbnail?id=1KB38Lgld43qNQ_IbxgOTO86ijOIxqPRU&sz=w1000)

### Code_Notebook_v1.ipynb
The Jupyter Notebook contains the main analysis. It covers:

- import and validation of the Sentinel-2 imagery and reference lake mask
- creation of 256 × 256 pixel image chips
- spatial training, validation and test subsets
- balancing of lake-containing and background chips
- four-band normalisation and augmentation
- definition and training of a U-Net-style CNN
- CNN probability-threshold selection and independent test evaluation
- full-study-area CNN inference
- NDWI calculation and threshold comparison
- precision, recall, F1 and IoU assessment
- CNN and NDWI error mapping
- comparison of lake representation by lake-size class

### Data/Sentinel2/
Sentinel2_CNN_4band.tif

`Sentinel2_CNN_4band.tif` is the Sentinel-2 raster. The notebook uses the bands in the order B02 (blue), B03 (green), B04 (red) and B08 (NIR).

### Data/Reference_Inventory/
DOI_lake_mask_10m.tif

`DOI_lake_mask_10m.tif` is the binary 10m reference lake mask from the 2020 Greater Himalaya glacial lake inventory, used in the analysis. Lake pixels are coded 1 and background pixels 0.

### Data/Derived_Data/
Generated outputs include:

CNN_256_chips/
final_unet_lake_segmentation.pth
cnn_final_results.json
CNN_lake_probability.tif
CNN_lake_mask_085.tif
CNN_DOI_error_map.tif
NDWI020_DOI_error_map.tif


The chip directory contains the generated train/validation/test chips, manifest and normalisation statistics. Derived outputs can be recreated by running the notebook.

## Software and dependencies
The workflow uses Python and the third-party packages listed in `requirements.json`:
- NumPy — numerical and raster-array processing
- Rasterio — geospatial raster input/output
- Matplotlib — plots and visualisations
- PyTorch — CNN definition, training and inference

The Python standard-library modules `pathlib`, `csv`, `json` and `random` are also used.

## Running the analysis
1. Create the folder structure shown above.
2. Place the required input rasters in `Data/Sentinel2' and 'Data/Reference_Inventory' respectively.
3. Install a compatible Python environment using `requirements.json`.
4. Open `Code_Notebook_v1.ipynb`.
5. Confirm that the notebook input paths point to `Data/Inputs/`.
6. Run the notebook sequentially from top to bottom.
7. Save generated outputs in `Data/Derived_Data/`.

## Key analytical settings
- Spatial resolution: 10m
- Sentinel-2 bands: B02, B03, B04, B08
- Chip size: 256 × 256 pixels
- Training chips: 108
- Validation chips: 22
- Test chips: 16
- CNN decision threshold: 0.85
- NDWI thresholds evaluated: 0.10, 0.15, 0.20 and 0.30
- Principal NDWI accuracy threshold: 0.20
- Sensitive NDWI candidate-detection threshold: 0.15
- Lake-level representation criterion: >50% of reference lake area classified as water

## Reproducibility notes
The Sentinel-2 raster and reference mask must have identical dimensions, CRS, affine transform and bounds. The notebook checks for these.

Training, validation and test chips are spatially separated by image columns. Background chips are sampled to balance lake chips within each subset. A fixed random seed of 42 is used for this background selection.

The reference lake mask is used as a comparison dataset rather than assumed to be error-free ground truth.
