DeepForest documentation discusses how we can improve our predictions by training it over our custom specific dataset. You can find it [here](https://deepforest.readthedocs.io/en/latest/better.html). 

The prebuilt models will perform better by adding data from the target area. We envision that at least some fine-tuning of the prebuilt model for the majority of scientific applications will be worthwhile. 

For training, we need to have training data. To make training data we need to make annotations and need to provide annotation data in CSV format or suitable format. **The below image depicts our CSV format for training data.**

<img src="https://github.com/monum/deep-forest-boston/blob/52031eca59273014613db2d56dcaac992ad3fe7f/Images/format_training.JPG" width="450" height="150">

There are various ways to make annotations. We can use tools available such as [ReactLabel](https://rectlabel.com/). (Supported on Mac OS)

But ultimately our training model needs data in the above CSV Format only. **We utilized [QGIS](https://www.qgis.org/en/site/) for preparing annotations.**

As the original data, we used here for training is in a very large size(number of pixels is 21120 * 21120). So preparing annotations for a large image would be a bit tough. So we used the tiles of 3000 * 3000 obtained after splitting the original tiles. We made annotations using QGIS on these smaller 3000 * 3000 tiles. 

**Python code implementation about how to make tiles of 3000 * 3000 original large tiles can be found in [Google Colaboratory Notebook](https://github.com/monum/deep-forest-boston/blob/838d004b9c530e527a0777b9ac31ea72c3e5607c/Github_of_gdal_split_save_tiles_creator.ipynb).** Initially, we hand-annotated the tree canopies and used the shapefiles to generate CSV.

**The tutorial to make annotations using QGIS can be found [here](https://github.com/monum/deep-forest-boston/blob/52031eca59273014613db2d56dcaac992ad3fe7f/Qgis_Tutorials/QgisTutorial_1.pdf).**

Making so many annotations takes a lot of time, hence we tried to use an alternate option. We ran the original DeepForest Model on our tiles and obtained predictions from it. DeepForest allows to export predictions in CSV format. We converted those CSV annotations to shapefiles format so that we can visualize it in QGIS and make modifications to it. The shapefile obtained from the predictions of Deepforest may miss some tree canopies and sometimes may label non-tree as a tree. So we need to modify the shapefile to accommodate the missed canopies and remove wrong predictions.   
 
**CSV to Shapefile conversion code can be found in this [Google Colaboratory Notebook](https://github.com/monum/deep-forest-boston/blob/ed626d008d63e676facb56da6a6ee43f41cfac9a/Jupyter_Notebooks/CSV_To_Shapefiles_code.ipynb). ( converts the bounding boxes predicted to a shapefile )**

**Detailed Tutorial to modify shapefiles can be found [here](https://github.com/monum/deep-forest-boston/blob/713f907606266ae0e7b94364c64aa8de79e3b107/Qgis_Tutorials/QgisTutorial_2.pdf).**

We tried to make annotations on every single tile of 3000 * 3000 from the original 22k * 22k tile by following the above procedure mentioned. We saved every tile and corresponding annotations in one folder which we will be using for training.

After modifying the shapefiles as obtained by the predictions of the model, we merge the individual shapefiles to get a shapefile for full-sized image. We then use the shapefiles for the full tile to get annotations from the shapefile to train our custom model.

**Training DeepForest on Boston specific dataset with shapefiles can be found in this [Google Colaboratory Notebook ](Jupyter_Notebooks/Github_Training_on_custom_dataset.ipynb).**

**After this step you can estimate accuracy in terms of Precision and Recall by the method mentioned in DeepForest and can be found [here](https://deepforest.readthedocs.io/en/latest/Evaluation.html).**

After training our custom model on Boston specific dataset, we saved the model weights, which can be used to predict canopies for our areas in the future. 

**Boston-specific trained model weights can be found [here.](https://drive.google.com/file/d/17DXncakyFgt8BmshS62XGvheidnh2wmD/view?usp=sharing)**

