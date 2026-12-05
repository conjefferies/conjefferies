## CNN Training Chips

This directory is used to store the 256 × 256 pixel image and mask chips generated from the Sentinel-2 imagery and reference lake inventory.

The chips are divided into training, validation and testing subsets using a spatial split.

### Expected contents:

Training, validation and testing image/mask chips.

normalisation_stats.json – Band normalisation statistics used during model training.

manifest.csv – Records the chip locations and dataset assignments.

These files are generated during preprocessing and aren't included in this repository.
