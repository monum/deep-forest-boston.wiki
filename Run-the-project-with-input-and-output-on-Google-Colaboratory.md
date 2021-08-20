We ran the original model of DeepForest (without training on Boston-specific data) and tried to interpret results. 

**Some of the observations are reported here:**

1. Original model gives many **false-positive predictions**.



<img src="https://github.com/monum/deep-forest-boston/blob/0352a42746d98d9750899680ed4d4bfe8c694c33/Images/original%20model%20op_falsePositive.png" width="450" height="400">



2. The model misses many genuine tree crowns:



<img src="https://github.com/monum/deep-forest-boston/blob/0352a42746d98d9750899680ed4d4bfe8c694c33/Images/original%20model%20op_missedcanopies.png" width="450" height="400">



So training on a Boston-specific dataset is very important to improve the results and to get accurate and correct Tree Canopies.

According to DeepForest Literature, the prebuilt model will always improve by adding data from the target area. Our work found that the worth of carefully chosen hand-annotation on Boston specific dataset can yield enormous improvements in predictions. We envision that at least some fine-tuning of the prebuilt model for the majority of scientific applications will be worthwhile.

**Details about how we did custom training on the Boston-specific dataset can be found [here](https://github.com/monum/deep-forest-boston/wiki/Details-about-Training-the-model-with-the-help-of-annotation-from-QGIS-(Optional)).** 

After training our custom model on Boston specific dataset, we saved the model weights, which can be used to predict canopies for our areas. **Drive Link for the trained model can be found [here](https://drive.google.com/file/d/17DXncakyFgt8BmshS62XGvheidnh2wmD/view?usp=sharing).**

Predictions from trained model: 

<img src="https://github.com/monum/deep-forest-boston/blob/0352a42746d98d9750899680ed4d4bfe8c694c33/Images/Trained%20model%20predictions.png" width="450" height="400">

As you can see here predictions are improved a lot and it is not giving any false predictions also it detected much better canopies compared to the original model. 

**If your input image is png/jpg file you can refer to this [Google Colaboratory Notebook](https://github.com/monum/deep-forest-boston/blob/bed373f1fd611402549fa83f58dd47d3e000af33/Jupyter_Notebooks/Github_Single_colab_without_tiff.ipynb).**

We were provided with Boston-specific Geotiff images (over 22k * 22k pixels). We created a single colab file; it just requires the path to the TIFF file on which we need to get predictions and a path to save smaller tiles of the original image. Ultimately, it shows the tree count on the smaller splitted tiles for the whole region on a map as a popup. A threshold can be used to decide whether we need to plant trees in the area or not. 

The below image shows the result which is visible on the colab file.

<img src="https://github.com/monum/deep-forest-boston/blob/094ef7c16e7ab98a5b5540344341874983b105ac/Images/Final_output.JPG
" width="600" height="400">

**A detailed implementation can be found in this [Google Colaboratory file](https://github.com/monum/deep-forest-boston/blob/main/Jupyter_Notebooks/DeepForest_single_Github_visualization_code.ipynb). (Only use this Colab file when you are using a Geotiff file as input.)**





