**DeepForest** is a python package for training and predicting individual tree crowns from airborne RGB imagery. DeepForest comes with a prebuilt model trained on data from the National Ecological Observatory Network. Users can extend this model by annotating and training custom models.

<img src="https://github.com/monum/deep-forest-boston/blob/2d2c93e41c94d76290fa33b2c96da23578ac9a9e/Images/Deep.JPG" width="400" height="400">

### Dataset Requirement:

1) For DeepForest to detect canopies Very High-Resolution Aerial Imagery is required. We used data that is related to Boston specific and having Ground Truth Resolution of 5cm Geotiff images.
2) Large tiles covering wide geographic extents cannot fit into memory during prediction and would yield poor results due to the density of bounding boxes. Often provided as geospatial .tif files, remote sensing data is best suited for the predict_tile(in-built function of DeepForest) function, which splits the tile into overlapping windows, performs prediction on each of the windows, and then reassembles the resulting annotations.
