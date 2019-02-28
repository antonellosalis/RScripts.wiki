What follows is a description of what it does the script: 
https://github.com/antonellosalis/RScripts/blob/master/SankeyAndTiles4LULC_Change.R

I had the curiosity to better understand the dynamics behind the **LULC Changes** in Uganda.

Once I had enough elements to evaluate the phenomenon I started to figured it out how to display it, this post is about the visualization of these data.

You will not find here statistical tests, just data arranged to be descriptive of the dynamics behind the deforestation and the forest degradation.

At the beginning I analysed the changes results in hectares, unfortunately in the diagrams all the small variations were not properly visualized (and valorised).

You can find a sample (fake) dataset here that can be renamed and imported in the script, you should prepare tables in this form if you want to use the script as it is: https://github.com/antonellosalis/RScripts/blob/master/LULCtest.csv

Now, if in the LULC2 the changes are very few (in hectares) this will be displayed with less details if compared with the other LULC classes.

The script therefore remove all the stable LULC and then organize the dataset in percentages.

Once done, the script output give two type of diagrams, Sankey and Tileplot.
### Tileplot
![Tileplot](https://github.com/antonellosalis/RScripts/blob/master/Tileall2000.png)
**Caption:** How to read this graphic: In the x axis the reference year (1990) in the y axis the year used to analyse the changes (2000). The graphic respond to this question: "How each LULC changed between 1990 and 2000?"

As my interest is specially in Forest LULC I included in the reference year only all the classes that can be included as forest:

![](https://github.com/antonellosalis/RScripts/blob/master/Tile2000.png)
### Sankey diagram
Now I can better see how the LULC is changing, it clearly seems that the Subsistence Farmland is somehow "devouring" all the LULC. but I found a better way to display it, the Sankey diagram:

![](https://github.com/antonellosalis/RScripts/blob/master/Sankey2000.png) 

It is important to note that here only **relative percentages** by classes are displayed, therefore both tropical forest types in the diagram are 100%.
I suggest to show no more than 2/4 classes in the first column, in order to keep clarity.

Is it clear that this visualization can be further improved by better aggregating the classes, but I think that is an acceptable starting point.

An upgraded version of the diagram will show the Area in hectares.

I am preparing a shiny version of it...but I'll need some time.

thank you for copying! :)




 
 