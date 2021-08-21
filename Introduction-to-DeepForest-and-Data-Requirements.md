**DeepForest** is a Python package for training and predicting individual tree crowns from aerial RGB imagery. DeepForest comes with a pre-built model trained on data from the National Ecological Observatory Network. Users can extend this model by annotating and training custom models.

<img src="https://github.com/monum/deep-forest-boston/blob/2d2c93e41c94d76290fa33b2c96da23578ac9a9e/Images/Deep.JPG" width="400" height="400">

### Data Requirements:

1) For DeepForest to detect canopies Very High-Resolution (VHR) Aerial Imagery is required. We used data that is related to Boston specific and having Ground Truth Resolution of 5cm Geotiff images.

2) Large tiles covering wide geographic extents cannot fit into memory during prediction and would yield poor results due to the density of bounding boxes. Often provided as geospatial .tif files, remote sensing data is best suited for the *predict_tile* function (a built-in function of DeepForest), which splits the tile into overlapping windows, performs prediction on each of the windows, and then reassembles the resulting annotations.

Let's see the following interpretation:
We ran our DeepForest Model over different patch sizes. A detailed notebook can be found [here](https://github.com/monum/deep-forest-boston/blob/838d004b9c530e527a0777b9ac31ea72c3e5607c/DeepForest_PatchComparision.ipynb). 

> Result when patch size = 900px
<img src="https://github.com/monum/deep-forest-boston/blob/fda69664490e33d008b31617bc4d96311d4417fa/Images/900px.JPG" width="400" height="300">

> Result when patch size = 600px
<img src="https://github.com/monum/deep-forest-boston/blob/fda69664490e33d008b31617bc4d96311d4417fa/Images/600px.JPG" width="400" height="300">

> Result when patch size = 300px
<img src="https://github.com/monum/deep-forest-boston/blob/fda69664490e33d008b31617bc4d96311d4417fa/Images/300px.JPG" width="400" height="300">


So you can clearly see that bounding boxes when patch_size = 300px, we are getting better predictions for this particular image.

According to DeepForest Literature, users are requested to try out a variety of patch sizes. For 0.1m data, 400-800px per window is appropriate, but it will depend on the density of tree plots. For coarser-resolution tiles, >800px patch sizes have been effective.

For our Boston-specific data, we used a patch size of 3000px. We tried out multiple options and finally settle down to this 3000px patch size as it is giving better predictions compared to the rest of other patch sizes. 

Mainly this patch size will play a role when you want to train the model for your custom dataset. In that case, you need to split your original image into the required patch size and then make annotations and then you will train your model. 

There is a Python script that will split original data into the required patch sizes. You can find the implementation [here](https://github.com/monum/deep-forest-boston/blob/838d004b9c530e527a0777b9ac31ea72c3e5607c/Github_of_gdal_split_save_tiles_creator.ipynb).

