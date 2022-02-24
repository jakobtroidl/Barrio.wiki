The ADF file allows adjusting the visualizations and settings to the individual needs of the user.

***
### Overview 

| Visualization              | Cardinality    | Description | Link          |
| ------------------------   | -------------- | ----------- | ------------- |
| [Distance Tree](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#distance-tree-low-cardinality)                       | Low            | visualizing distances between hierarchical organized structures                     | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-tree.png" alt="drawing" width="70"/>            |
| [Dendrite Abstraction 1](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#dendrite-abstraction-1-low-cardinality)     | Low            | detailed but abstract visualization of a dendrite, its mitochondira and its spines  | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-1.png" alt="drawing" width="70"/>              |
| [Histogram](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#histogram-low-cardinality)                               | Low            | detailed visualization of distributions            | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/histogram.png" alt="drawing" width="70"/>                 |
| [(Grouped) Bar Chart](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#bar-chart-medium-cardinality)                  | Medium         | efficient comparison of many objects with a single quantitative value organized in groups            | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/barchart.png" alt="drawing" width="70"/>              |
| [Viloin Plot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#violin-plot-medium-cardinality)                        | Medium         | detailed and space efficient visualization of distributions            | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/violin-plot.png" alt="drawing" width="70"/>             |
| [Dendrite Abstraction 2](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#dendrite-abstraction-2-medium-cardinality)  | Medium         | compact abstraction of dendrites, their mitochondria and spines. good for comparing dendrites.            | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-2.png" alt="drawing" width="70"/>              |
| [Scatterplot](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#scatterplot-high-cardinality)                          | High           | visualizing two quantitative values of many objects             | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/scatterplot.png" alt="drawing" width="70"/>             |
| [Distance Matrix](https://github.com/jakobtroidl/Barrio/wiki/03---Available-Visualizations#distance---matrix-high-cardinality)                | High           |  quickly compare a quantitaive value of objects in relation to two properties (x, y position)           | <img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-matrix.png" alt="drawing" width="70"/>             |

***

### Distance Tree: Low Cardinality
```json
{
   "name": "distance-tree",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["related-synapses", "surrounding-synapses"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-tree.png" alt="drawing" width="500"/>

***

### Dendrite Abstraction 1: Low Cardinality
```json
{
   "name": "dendrite-abstraction-1",
   "target_type": "mitochondria"
}
```
### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-1.png" alt="drawing" width="500"/>

***

### Histogram: Low Cardinality
```json
{
   "name": "histogram",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-cell-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** number of bins in the histogram is fixed

**adjustable:** number of bins in the histogram can be adjusted through a slider in the UI

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/histogram.png" alt="drawing" width="500"/>

***

### Bar Chart: Medium Cardinality
```json
{
   "name": "bar-chart",
   "header": "add header name here",
   "y-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/barchart.png" alt="drawing" width="600"/>


***

### Violin Plot: Medium Cardinality
```json
{
   "name": "violin-plot",
   "target_type": "mitochondria",
   "bins": "distance-to-cell-membrane",
   "normalized": [true, false]
}
```

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/violin-plot.png" alt="drawing" width="800"/>

***





### Dendrite Abstraction 2: Medium Cardinality
```json
{
   "name": "dendrite-abstraction-2",
   "target_type": "mitochondria"
}
```
### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/dendrite-abstraction-2.png" alt="drawing" width="500"/>
***

### Scatterplot: High Cardinality
```json
{
   "name": "scatter-plot",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   },
   "y-axis": {
     "label": "blabla",
     "attribute": [ "mito-min-distance-to-cell", "syn-volume", "syn-surface-area", "mito-volume", "mito-surface-area", "syn-close-mitos",
                    "mito-spine-coverage", "mito-surface-closer-than-threshold"]
   },
   "params": ["fixed", "adjustable"]
}
```

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/scatterplot.png" alt="drawing" width="800"/>

***



### Distance - Matrix: High Cardinality
```json
{
   "name": "distance-matrix",
   "header": "add header name here",
   "x-axis": {
     "label": "blabla",
     "attribute": ["mito-synapse-distance"]
   },
   "params": ["fixed", "adjustable"]
}
```
**fixed:** displays only synapses that belong to the mitochondrion cell

**adjustable:** synapses that not belong to the mitochondrions cell are also taken into account. A threshold distance is adjustable using a slider

### Example 
<img src="https://github.com/jakobtroidl/Barrio/blob/master/doc/images/distance-matrix.png" alt="drawing" width="800"/>



***


