## Prerequisites
* Data readable by Barrio. Check out the specifications [here](https://github.com/jakobtroidl/Barrio/wiki/02---Input-files). Alternatively, [reach out](mailto:jtroidl@g.harvard.edu) to get access to precomputed data. 
* Project is set up and built correctly. For instructions check out this [page](https://github.com/jakobtroidl/Barrio/wiki/01---Getting-Started).
* Precompute neighborhood characteristics such as distances between objects by setting the flag `RECOMPUTE_DATA` to `TRUE` in `globalParameters.h` and let the program run in `release` mode. Depending on your data size and machine, this can take between 1-2 hours of computation time.  



## Let's go
In this tutorial, we describe how to set up a very simple analysis scenario, including one scenario subtasks and its three different cardinality visualizations. 


### Setup a simple analysis definition file (ADF)

Replace the current content of `adf.json` in the root directory of this project with the following description. 

```json 
[
  {
    "scenario": "Mitochondria Analysis",
    "datasets": ["mouse_3"],
    "scenario_subtasks": [
      {
        "name": "ST2: mito placement",
        "target_type": "mitochondria",
        "low_cardinality_vis": {
          "id": 3,
          "name": "cumulative-histogram",
          "bins": "distance-to-cell-membrane",
          "normalized": true,
          "params": "fixed"
        },
        "medium_cardinality_vis": {
          "id": 4,
          "name": "violin-plot",
          "bins": "distance-to-cell-membrane",
          "normalized": true
        },
        "high_cardinality_vis": {
          "id": 5,
          "name": "scatter-plot",
          "x-axis": {
            "label": "% of mito closer than 50 nm to cell membrane",
            "attribute": "surf-percentage",
            "threshold": 0.05
          },
          "y-axis": {
            "label": "mitochondria volume in cubic microns",
            "attribute": "mito-volume"
          }
        }
      }
    ]
  }
]
```

### Start Barrio
Once the ADF has been added, start Barrio. You should see three little icons on the left side of the user interface. Each icon stands for one visualization method you specified in the ADF. Select a view neighborhoods from the list view. Next, change the visualization to a higher cardinality (if not done automatically). Barrio then rearranges the selected views.

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/tutorial-figure.png" alt="drawing" width="400"/>

### Play with different ADF configurations
Take a look at the different configuration options for the [histogram](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#histogram-visualization), the [violinplot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#violin-plot-visualization), and the [scatterplot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#scatterplot-visualization). Change the parameters in the ADF and restart Barrio. Depending on which changes you made, you might see different data values mapped onto the axes of the scatterplot or an additional slider that you can use now to adjust the number of bins in the histogram. 


