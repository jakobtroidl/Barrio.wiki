### Overview

Here we summarize the visualizations that are currently available. The table lists each visualization method, its comparison cardinality (low, medium, high), and a short description. An example of how these visualization can be combined to an analysis definition file can be found [here](https://github.com/jakobtroidl/Barrio/blob/master/adf.json).

| Visualization              | Cardinality    | Description | Preview          |
| ------------------------   | -------------- | ----------- | ------------- |
| [Distance Tree](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#distance-tree-visualization)                       | Low            | The distance tree visualization is used for showing distances between hierarchically organized structures.                                                          | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-tree.png" alt="drawing" width="70"/>              |
| [Dendrite Abstraction 1](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#dendrite-abstraction-1-visualization)     | Low            | The dendrite abstraction level 1 shows a detailed visual abstraction of a dendrite, its mitochondria, and its spines.                                               | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-1.png" alt="drawing" width="70"/>     |
| [Histogram](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#histogram-visualization)                               | Low            | A histogram is suited for the detailed visualization of distributions.                                                                                              | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/histogram.png" alt="drawing" width="70"/>                  |
| [(Grouped) Bar Chart](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#bar-chart-visualization)                     | Medium         | A grouped bar chart is an efficient way to compare many objects with a single quantitative value organized into groups.                                             | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/barchart.png" alt="drawing" width="70"/>                   |
| [Viloin Plot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#violin-plot-visualization)                           | Medium         | A set of juxtaposed violin plots provides detailed and space-efficient visualization and comparison of distributions.                                               | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/violin-plot.png" alt="drawing" width="70"/>                |
| [Dendrite Abstraction 2](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#dendrite-abstraction-2-visualization)     | Medium         | The dendrite abstraction level 2 shows a compact abstraction of dendrites, their mitochondria, and spines. It is especially well suited for comparing dendrites.    | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-2.png" alt="drawing" width="70"/>     |
| [Scatterplot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#scatterplot-visualization)                           | High           | Scatterplots are a scalable method to visualize two quantitative values of many objects.                                                                            | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/scatterplot.png" alt="drawing" width="70"/>                |
| [Distance Matrix](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#distance---matrix-visualization)                 | High           | The distance matrix helps to quickly compare a quantitative value of many objects in relation to two properties (x, y position in the matrix).                      | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-matrix.png" alt="drawing" width="70"/>            |

***

### Distance Tree Visualization

* **Best use**: Visualizing and comparing a low number of hierarchically ordered objects and their distances.
* **Comparison use**: For low cardinality comparison (comparing a low number of structures).
* **Required data**: A hierarchal structure and quantitative values describing the hierarchy. 

```json
{
   "name": "distance-tree",
   "header": "add header name here",
   "x-axis": {
     "label": "add label here",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["related-synapses", "surrounding-synapses"]
}
```

#### Parameters

* **mito-synapse-distance**: maps distances between a mitochondrion and synapses onto the distance tree visualization. The *related-synapses* and the *surrounding-synapses* parameters determine which synapses are taken into account. 
* **related-synapses:** displays only synapses that belong to the mitochondrion cells.
* **surrounding-synapses:** synapses that not belong to the mitochondrions cell are also taken into account. The threshold distance is adjustable using a slider.

#### Example

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-tree.png" alt="drawing" width="500"/>

***

### Dendrite Abstraction 1 Visualization

* **Best use**: Visualizing and comparing a low number of dendrites and the relation of mitochondria with their dendritic spines.
* **Comparison use**: For low cardinality comparison (comparing a low number of structures).
* **Required data**: Segmented dendritic spines and quantitative information about the dendrites, mitochondria and spines. An example can be found [here](https://github.com/jakobtroidl/Barrio/blob/master/data/skeletons.json).

```json
{
   "name": "dendrite-abstraction-1",
}
```

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-1.png" alt="drawing" width="500"/>

***

### Histogram Visualization

* **Best use**: Visualizing and comparing a low number of distance distributions.
* **Comparison use**: For low cardinality comparison (comparing a low number of structures).
* **Required data**: A distribution of values (e.g. distances).

```json
{
   "name": "cummulative-histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "add a label name here",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```

#### Parameters

* **mito-cell-distance**: The distances between the mitochondrions surface and the cell membrane are mapped to the histogram visualization.
* **fixed:** The number of bins in the histogram is fixed.
* **adjustable:** The number of bins in the histogram can be adjusted through a slider in the UI.

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/histogram.png" alt="drawing" width="500"/>

***

### Bar Chart Visualization

* **Best use**: Visualizing and comparing a low number of distance distributions.
* **Comparison use**: For medium cardinality comparison (comparing a medium number of structures).
* **Required data**: A distribution of values (e.g. distances).

```json
{
   "name": "grouped-bar-chart",
   "header": "add header name here",
   "y-axis": {
     "label": "add a label here",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```

#### Parameters

* **mito-synapse-distance**: map the distances between mitochondria and surrounding synapses to the bar chart.
* **fixed:** displays only synapses that belong to the mitochondrion cell
* **adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. The threshold distance is adjustable using a slider.

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/barchart.png" alt="drawing" width="600"/>

***

### Violin Plot Visualization

* **Best use**: Visualizing and comparing a medium number of distance distributions. More space efficient that the histogram. 
* **Comparison use**: For medium cardinality comparison (comparing a medium number of structures).
* **Required data**: A distribution of values (e.g. distances).

```json
{
   "name": "violin-plot",
   "bins": "distance-to-cell-membrane",
   "normalized": [true, false]
}
```

#### Parameters

* **normalized**: If true the area of all juxtaposed violins is the same, if false then the area of the violin scales with the size of the structure (e.g., the mitochondrion).

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/violin-plot.png" alt="drawing" width="800"/>

***

### Dendrite Abstraction 2 Visualization

* **Best use**: Visualizing and comparing a medium number of dendrites, their mitochondria and spines.
* **Comparison use**: For medium cardinality comparison (comparing a medium number of structures).
* **Required data**: Segmented dendritic spines and quantitative information about the dendrites, mitochondria and spines. An example can be found [here](https://github.com/jakobtroidl/Barrio/blob/master/data/skeletons.json).

```json
{
   "name": "dendrite-abstraction-2",
}
```

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-2.png" alt="drawing" width="500"/>

***

### Scatterplot Visualization

* **Best use**: Visualizing and comparing a high number of neighborhoods characterized through two quantitative attributes.
* **Comparison use**: For high cardinality comparison (comparing a high number of structures).
* **Required data**: At least two quantitative attributes per neighborhood and a optional third one to map to the dot color.

```json
{
   "name": "scatter-plot",
   "header": "add header name here",
   "x-axis": {
     "label": "add a label here",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   },
   "y-axis": {
     "label": "add a label here",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   }
}
```

#### Parameters
* **mito-min-distance-to-cell**: Minimal distance of mitochondrion to cell membrane. 
*  **syn-volume**: Volume of the synaptic cleft.
*  **syn-surface-area**: Surface area of the pre- and postsynaptic axon / dendritic parts.
*  **mito-volume**: Volume of a mitochondrion.
*  **mito-surface-area**: Surface area of a mitochondrion.
*  **syn-close-mitos**: Number of close mitochondria to a specific synapse. Needs additional threshold as parameter. See example [here](https://github.com/jakobtroidl/Barrio/blob/master/adf.json).
*  **mito-spine-coverage**: Number of spines covered by a specific mitochondrion.
*  **mito-surface-closer-than-threshold**: The percentage of a mitochondrions surface that is closer than a specific threhold to the cell membrane. Needs additional threshold as parameter. See example [here](https://github.com/jakobtroidl/Barrio/blob/master/adf.json).

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/scatterplot.png" alt="drawing" width="800"/>

***

### Distance Matrix Visualization

* **Best use**: Visualizing and comparing a high number of neighborhoods characterized through a single quantitative attributes and two categorical values.
* **Comparison use**: For high cardinality comparison (comparing a high number of structures).
* **Required data**: At least a quantitative value per neighborhood and two categorical values (e.g. synapse name and mitochondrion name).

```json
{
   "name": "distance-matrix",
   "header": "add header name here",
   "x-axis": {
     "label": "add a label here",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```

#### Parameters

* **mito-synapse-distance:** map the distance between a synapse and a mitochondrion on the cells of the distance matrix. 
* **fixed:** displays only synapses that belong to the mitochondrion cell.
* **adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider.

#### Example 

<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-matrix.png" alt="drawing" width="800"/>

***
