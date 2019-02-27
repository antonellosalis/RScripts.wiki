I had the curiosity to better understand the dynamics behind the LULC Changes in Uganda.

Once I had enough elements to evaluate the phenomenon I started to figured it out how to display it, this post is about the visualization of these data.

You cannot find here statistical tests, just data arranged to be descriptive.

At the beginning I analysed the Area results in hectares, unfortunately in the visualization all the small area changes are not properly visualized.

A sample (fake) dataset here: https://github.com/antonellosalis/RScripts/blob/master/LULCtest.csv

Now, if the LULC2 changes are very few (in hectares) this can be displayed with less details if compared with the other LULC classes.

The script therefore remove all the stable land and the organize the dataset in percentages.

Once done, the script output give two type of diagrams, Sankey and Tileplot.
### # Tileplot
![Tileplot](https://github.com/antonellosalis/RScripts/blob/master/Tileall2000.png)
**Caption:** How to read this graphic: In the x axis the reference year (1990) in the y axis the year used to analyse the changes (2000). The graphic respond to this question: "How each LULC changed between 1990 and 2000?"

As my interest in specially in forest I included in the reference year only all the classes that can be included as forest:

![](https://github.com/antonellosalis/RScripts/blob/master/Tile2000.png)

Now I can better see how the LULC is changing, but I found a better way to display it, the Sankey diagram:

![](https://github.com/antonellosalis/RScripts/blob/master/Sankey2000.png) 

It is important to note that here only **relative differences** by classes are displayed, therefore both tropical forest types in the diagram are 100%.

An upgraded version of the diagram will show the Area in hectares.




 
 